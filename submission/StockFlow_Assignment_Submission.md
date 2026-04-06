# StockFlow Take-Home Submission (Python + Django REST Framework)

I structured the response in three sections to match the assignment format.

## Part 1: Code Review and Debugging

### Given code

```python
@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json

    # Create new product
    product = Product(
        name=data['name'],
        sku=data['sku'],
        price=data['price'],
        warehouse_id=data['warehouse_id']
    )

    db.session.add(product)
    db.session.commit()

    # Update inventory count
    inventory = Inventory(
        product_id=product.id,
        warehouse_id=data['warehouse_id'],
        quantity=data['initial_quantity']
    )

    db.session.add(inventory)
    db.session.commit()

    return {"message": "Product created", "product_id": product.id}
```

### Issues, impact, and fixes

1. Missing request validation
- Issue: Direct key access (`data['name']`) assumes payload is complete and valid.
- Production impact: malformed payloads cause 500 errors instead of 400 responses.
- Fix: use DRF serializer validation and explicit validation errors.

2. Non-atomic writes
- Issue: Product is committed first, inventory is committed later.
- Production impact: if inventory write fails, product remains partially created.
- Fix: use a single `transaction.atomic()` block.

3. Wrong data model for multi-warehouse
- Issue: Product contains `warehouse_id` directly.
- Production impact: product cannot exist in multiple warehouses as required.
- Fix: product should be warehouse-agnostic; warehouse stock belongs in `Inventory(product, warehouse)`.

4. SKU uniqueness not safely enforced
- Issue: no database uniqueness handling shown.
- Production impact: duplicate SKU race conditions in concurrent requests.
- Fix: unique constraint + `IntegrityError` handling.

5. Decimal safety for price
- Issue: no strict decimal validation.
- Production impact: floating-point precision bugs in pricing.
- Fix: `DecimalField(max_digits=12, decimal_places=2)`.

6. Tenant/authorization safety gap
- Issue: warehouse ownership is not validated.
- Production impact: cross-company data integrity and security issues.
- Fix: verify `warehouse.company_id == request.user.company_id`.

7. Optional fields not handled
- Issue: `initial_quantity` assumed mandatory.
- Production impact: valid requests fail unexpectedly.
- Fix: default optional value to 0.

8. Missing inventory movement history
- Issue: no audit entry for opening stock.
- Production impact: no explainability for stock changes.
- Fix: write `InventoryMovement` row when opening stock is provided.

9. Response semantics weak
- Issue: returns minimal body and default status.
- Production impact: weaker API contract for clients.
- Fix: return `201 Created` with created product summary.

### Corrected endpoint (DRF)

```python
from decimal import Decimal

from django.db import IntegrityError, transaction
from rest_framework import serializers, status
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView


# Model assumptions used here:
# Product(company, name, sku, price)
# Warehouse(company)
# Inventory(company, product, warehouse, quantity, reserved_qty)
# InventoryMovement(company, product, warehouse, change_qty, reason, created_by)


class CreateProductInputSerializer(serializers.Serializer):
    name = serializers.CharField(max_length=255)
    sku = serializers.CharField(max_length=64)
    price = serializers.DecimalField(max_digits=12, decimal_places=2, min_value=Decimal("0.01"))
    warehouse_id = serializers.IntegerField()
    initial_quantity = serializers.DecimalField(
        max_digits=14,
        decimal_places=3,
        min_value=Decimal("0"),
        required=False,
        default=Decimal("0"),
    )


class CreateProductAPIView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request):
        serializer = CreateProductInputSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        data = serializer.validated_data

        company_id = getattr(request.user, "company_id", None)
        if not company_id:
            return Response({"detail": "User company mapping missing."}, status=status.HTTP_403_FORBIDDEN)

        warehouse = Warehouse.objects.filter(id=data["warehouse_id"], company_id=company_id).first()
        if not warehouse:
            return Response({"detail": "Warehouse not found for your company."}, status=status.HTTP_404_NOT_FOUND)

        try:
            with transaction.atomic():
                product = Product.objects.create(
                    company_id=company_id,
                    name=data["name"],
                    sku=data["sku"],
                    price=data["price"],
                )

                inventory, _ = Inventory.objects.get_or_create(
                    company_id=company_id,
                    product=product,
                    warehouse=warehouse,
                    defaults={"quantity": data["initial_quantity"], "reserved_qty": Decimal("0")},
                )

                if data["initial_quantity"] > 0:
                    InventoryMovement.objects.create(
                        company_id=company_id,
                        product=product,
                        warehouse=warehouse,
                        change_qty=data["initial_quantity"],
                        reason="opening_stock",
                        created_by=request.user,
                    )

        except IntegrityError:
            return Response({"detail": "SKU already exists."}, status=status.HTTP_409_CONFLICT)

        return Response(
            {
                "message": "Product created",
                "product": {
                    "id": product.id,
                    "name": product.name,
                    "sku": product.sku,
                    "price": str(product.price),
                },
                "inventory": {
                    "warehouse_id": warehouse.id,
                    "quantity": str(inventory.quantity),
                },
            },
            status=status.HTTP_201_CREATED,
        )
```

## Part 2: Database Design

### Django ORM schema (equivalent to SQL design)

```python
from django.conf import settings
from django.db import models


class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True


class Company(TimeStampedModel):
    name = models.CharField(max_length=255)


class Warehouse(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE, related_name="warehouses")
    name = models.CharField(max_length=255)
    code = models.CharField(max_length=64, blank=True, null=True)
    is_active = models.BooleanField(default=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["company", "name"], name="uq_warehouse_company_name"),
        ]


class ProductType(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE, related_name="product_types")
    name = models.CharField(max_length=120)
    low_stock_threshold = models.IntegerField(default=10)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["company", "name"], name="uq_product_type_company_name"),
        ]


class Product(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE, related_name="products")
    product_type = models.ForeignKey(ProductType, on_delete=models.SET_NULL, null=True, blank=True)
    name = models.CharField(max_length=255)
    sku = models.CharField(max_length=64)
    price = models.DecimalField(max_digits=12, decimal_places=2)
    low_stock_threshold = models.IntegerField(null=True, blank=True)
    is_bundle = models.BooleanField(default=False)
    is_active = models.BooleanField(default=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["company", "sku"], name="uq_product_company_sku"),
        ]


class ProductBundleComponent(TimeStampedModel):
    bundle_product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name="bundle_components")
    component_product = models.ForeignKey(Product, on_delete=models.PROTECT, related_name="used_in_bundles")
    component_qty = models.DecimalField(max_digits=12, decimal_places=3)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["bundle_product", "component_product"], name="uq_bundle_component"),
            models.CheckConstraint(
                check=~models.Q(bundle_product=models.F("component_product")),
                name="ck_bundle_not_self",
            ),
        ]


class Inventory(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE, related_name="inventory_rows")
    product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name="inventory_rows")
    warehouse = models.ForeignKey(Warehouse, on_delete=models.CASCADE, related_name="inventory_rows")
    quantity = models.DecimalField(max_digits=14, decimal_places=3, default=0)
    reserved_qty = models.DecimalField(max_digits=14, decimal_places=3, default=0)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["product", "warehouse"], name="uq_inventory_product_warehouse"),
            models.CheckConstraint(check=models.Q(quantity__gte=0), name="ck_inventory_qty_non_negative"),
            models.CheckConstraint(check=models.Q(reserved_qty__gte=0), name="ck_inventory_reserved_non_negative"),
        ]
        indexes = [
            models.Index(fields=["company", "warehouse", "product"], name="idx_inventory_company_wh_prod"),
        ]


class InventoryMovement(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE)
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    warehouse = models.ForeignKey(Warehouse, on_delete=models.CASCADE)
    change_qty = models.DecimalField(max_digits=14, decimal_places=3)
    reason = models.CharField(max_length=32)
    reference_type = models.CharField(max_length=50, blank=True, null=True)
    reference_id = models.BigIntegerField(blank=True, null=True)
    created_by = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.SET_NULL, null=True, blank=True)


class Supplier(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE, related_name="suppliers")
    name = models.CharField(max_length=255)
    contact_email = models.EmailField(blank=True, null=True)
    is_active = models.BooleanField(default=True)


class SupplierProduct(TimeStampedModel):
    company = models.ForeignKey(Company, on_delete=models.CASCADE)
    supplier = models.ForeignKey(Supplier, on_delete=models.CASCADE)
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    supplier_sku = models.CharField(max_length=64, blank=True, null=True)
    is_primary = models.BooleanField(default=False)
    is_active = models.BooleanField(default=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["supplier", "product"], name="uq_supplier_product"),
        ]


class SalesOrder(TimeStampedModel):
    STATUS_COMPLETED = "completed"
    STATUS_CANCELLED = "cancelled"

    company = models.ForeignKey(Company, on_delete=models.CASCADE)
    warehouse = models.ForeignKey(Warehouse, on_delete=models.CASCADE)
    ordered_at = models.DateTimeField()
    status = models.CharField(max_length=20, default=STATUS_COMPLETED)


class SalesOrderLine(TimeStampedModel):
    sales_order = models.ForeignKey(SalesOrder, on_delete=models.CASCADE, related_name="lines")
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    quantity = models.DecimalField(max_digits=12, decimal_places=3)
    unit_price = models.DecimalField(max_digits=12, decimal_places=2)
```

### Missing requirements and questions I would clarify

1. Should SKU be globally unique across all companies or per company?
2. Should alerts use available stock (`quantity - reserved_qty`) or gross quantity?
3. Exact definition of recent sales window (7, 30, or 60 days)?
4. Supplier selection rule when multiple suppliers exist (primary, cheapest, fastest)?
5. Should inactive products/warehouses be excluded from alerts?
6. Should negative inventory be allowed for backorders?
7. Bundle stock policy: alert on bundle, components, or both?
8. Are quantities always integers or can they be fractional?
9. Any multi-currency requirement for pricing and costs?
10. Any audit/compliance retention requirements for movement history?

### Design choices and rationale

1. Inventory is modeled as `product x warehouse` to support multi-warehouse stock.
2. Movement ledger is separate for traceability and auditability.
3. DB constraints enforce correctness under concurrency.
4. Indexes target common alert/reporting query patterns.
5. Supplier mapping supports many suppliers per product with primary preference.
6. Bundle table supports composite products without duplicating product records.

## Part 3: API Implementation (DRF)

Endpoint: `GET /api/companies/{company_id}/alerts/low-stock`

### Assumptions used

1. Recent sales means last 30 days.
2. Sales activity is evaluated per product per warehouse.
3. `days_until_stockout = ceil(current_stock / avg_daily_sales)`.
4. If no preferred supplier exists, supplier is `null`.
5. Available stock is `max(quantity - reserved_qty, 0)`.
6. Threshold precedence: product override > product type threshold > default 10.

### DRF implementation

```python
from decimal import Decimal, ROUND_CEILING

from django.db.models import F, Sum
from django.utils import timezone
from rest_framework import serializers, status
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView


class SupplierMiniSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    name = serializers.CharField()
    contact_email = serializers.EmailField(allow_null=True)


class LowStockAlertSerializer(serializers.Serializer):
    product_id = serializers.IntegerField()
    product_name = serializers.CharField()
    sku = serializers.CharField()
    warehouse_id = serializers.IntegerField()
    warehouse_name = serializers.CharField()
    current_stock = serializers.DecimalField(max_digits=14, decimal_places=3)
    threshold = serializers.IntegerField()
    days_until_stockout = serializers.IntegerField()
    supplier = SupplierMiniSerializer(allow_null=True)


class LowStockAlertsResponseSerializer(serializers.Serializer):
    alerts = LowStockAlertSerializer(many=True)
    total_alerts = serializers.IntegerField()


def _days_until_stockout(current_stock: Decimal, avg_daily_sales: Decimal) -> int:
    if current_stock <= 0:
        return 0
    if avg_daily_sales <= 0:
        return 9999
    return int((current_stock / avg_daily_sales).quantize(Decimal("1"), rounding=ROUND_CEILING))


class LowStockAlertsAPIView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request, company_id: int):
        company = Company.objects.filter(id=company_id).first()
        if not company:
            return Response({"detail": "Company not found."}, status=status.HTTP_404_NOT_FOUND)

        if getattr(request.user, "company_id", None) != company_id:
            return Response({"detail": "Forbidden."}, status=status.HTTP_403_FORBIDDEN)

        window_start = timezone.now() - timezone.timedelta(days=30)

        # Aggregate recent sales into average daily sales per (product, warehouse).
        recent_sales_rows = (
            SalesOrderLine.objects.filter(
                sales_order__company_id=company_id,
                sales_order__ordered_at__gte=window_start,
                sales_order__status=SalesOrder.STATUS_COMPLETED,
            )
            .values("product_id", "sales_order__warehouse_id")
            .annotate(total_sold=Sum("quantity"))
        )

        sales_velocity = {}
        for row in recent_sales_rows:
            key = (row["product_id"], row["sales_order__warehouse_id"])
            sales_velocity[key] = Decimal(row["total_sold"] or 0) / Decimal("30")

        inventory_rows = (
            Inventory.objects.filter(company_id=company_id)
            .select_related("product", "product__product_type", "warehouse")
            .annotate(available_stock=F("quantity") - F("reserved_qty"))
        )

        supplier_rows = (
            SupplierProduct.objects.filter(
                company_id=company_id,
                product_id__in={inv.product_id for inv in inventory_rows},
                is_active=True,
                supplier__is_active=True,
            )
            .select_related("supplier")
            .order_by("product_id", "-is_primary", "id")
        )

        preferred_supplier = {}
        for row in supplier_rows:
            if row.product_id not in preferred_supplier:
                preferred_supplier[row.product_id] = row.supplier

        alerts = []
        for inv in inventory_rows:
            avg_daily_sales = sales_velocity.get((inv.product_id, inv.warehouse_id), Decimal("0"))

            # Rule: only products with recent sales activity.
            if avg_daily_sales <= 0:
                continue

            if inv.product.low_stock_threshold is not None:
                threshold = int(inv.product.low_stock_threshold)
            elif inv.product.product_type_id and inv.product.product_type.low_stock_threshold is not None:
                threshold = int(inv.product.product_type.low_stock_threshold)
            else:
                threshold = 10

            current_stock = inv.available_stock if inv.available_stock > 0 else Decimal("0")

            if current_stock < threshold:
                supplier = preferred_supplier.get(inv.product_id)
                alerts.append(
                    {
                        "product_id": inv.product_id,
                        "product_name": inv.product.name,
                        "sku": inv.product.sku,
                        "warehouse_id": inv.warehouse_id,
                        "warehouse_name": inv.warehouse.name,
                        "current_stock": current_stock,
                        "threshold": threshold,
                        "days_until_stockout": _days_until_stockout(current_stock, avg_daily_sales),
                        "supplier": (
                            {
                                "id": supplier.id,
                                "name": supplier.name,
                                "contact_email": supplier.contact_email,
                            }
                            if supplier
                            else None
                        ),
                    }
                )

        payload = {"alerts": alerts, "total_alerts": len(alerts)}
        serializer = LowStockAlertsResponseSerializer(payload)
        return Response(serializer.data, status=status.HTTP_200_OK)
```

### URL mapping

```python
from django.urls import path

urlpatterns = [
    path(
        "api/companies/<int:company_id>/alerts/low-stock",
        LowStockAlertsAPIView.as_view(),
        name="company-low-stock-alerts",
    ),
]
```

### Edge cases handled

1. Company not found -> 404.
2. Unauthorized company access -> 403.
3. No recent sales -> no alert for that product-warehouse pair.
4. Missing supplier -> `supplier: null`.
5. Negative available stock scenario handled by clamping to 0.
6. Missing thresholds handled by default threshold.
7. Velocity <= 0 avoided to prevent divide-by-zero behavior.
