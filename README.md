# Django Advanced ORM - E-Commerce Backend

A comprehensive Django REST Framework project demonstrating advanced ORM concepts through a realistic e-commerce application. This project showcases complex query optimizations, aggregations, annotations, and business intelligence features.

## Features

- **Advanced Query Optimization** - `select_related()`, `prefetch_related()`, and strategic database indexing
- **Complex Aggregations** - `Count`, `Sum`, `Avg`, `Max`, `Min` with conditional filters
- **F Expressions & Annotations** - Dynamic field calculations like profit margins and revenue
- **Subqueries & Exists** - `OuterRef`, `Subquery`, `Exists` for complex lookups
- **Conditional Logic** - `Case/When` expressions for data categorization
- **Date Operations** - `TruncDate`, `TruncMonth`, `ExtractYear` for trend analysis
- **Business Analytics** - Customer LTV, revenue trends, inventory management
- **API Documentation** - Auto-generated OpenAPI/Swagger documentation

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Django 5.0 | Web framework |
| Django REST Framework | API development |
| DRF Spectacular | OpenAPI documentation |
| Django Filter | Advanced query filtering |
| SQLite/PostgreSQL | Database |
| Faker | Test data generation |

## Project Structure

```
Django-Advance-ORM/
├── ecommerce_be/              # Project configuration
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── shop/                      # Main application
│   ├── models.py              # 5 core models with relationships
│   ├── views.py               # ViewSets with 20+ custom actions
│   ├── serializers.py         # DRF serializers
│   ├── urls.py
│   ├── admin.py
│   └── management/
│       └── commands/
│           └── generate_test_data.py
├── manage.py
└── requirements.txt
```

## Database Models

### Entity Relationship

```
Category (1) ──────< Product (Many)
    │
    └── Subcategories (self-referential)

Customer (1) ──────< Order (Many)
    │
    └── User (1:1)

Order (1) ──────< OrderItem (Many) >────── Product
```

### Models Overview

| Model | Key Fields | Features |
|-------|------------|----------|
| **Category** | name, description, parent | Hierarchical categories with self-referential FK |
| **Product** | name, price, cost, stock, category | Profit margin calculation, stock tracking |
| **Customer** | user, phone, address, city, country | OneToOne with Django User |
| **Order** | customer, status, total_amount | Status workflow (pending → delivered) |
| **OrderItem** | order, product, quantity, price | Price snapshot at order time |

## API Endpoints

### Base Resources

| Endpoint | Methods | Description |
|----------|---------|-------------|
| `/api/categories/` | GET, POST, PUT, DELETE | Category CRUD |
| `/api/products/` | GET, POST, PUT, DELETE | Product CRUD |
| `/api/customers/` | GET, POST, PUT, DELETE | Customer CRUD |
| `/api/orders/` | GET, POST, PUT, DELETE | Order CRUD |

### Analytics Endpoints

#### Products
| Endpoint | Description | ORM Features |
|----------|-------------|--------------|
| `/api/products/by_price_category/` | Group products by price range | `Case/When`, aggregations |
| `/api/products/top_sellers/` | Best selling products | `Count`, `Sum`, `F expressions` |
| `/api/products/low_stock/` | Low stock alerts | Threshold filtering |
| `/api/products/never_ordered/` | Products never sold | `Subquery`, `Exists` |
| `/api/products/profit_analysis/` | Profitability metrics | `F expressions`, `Round` |

#### Customers
| Endpoint | Description | ORM Features |
|----------|-------------|--------------|
| `/api/customers/analysis/` | Detailed customer behavior | Multi-level traversal, aggregations |
| `/api/customers/vip_customers/` | High-value customers | Conditional filtering |
| `/api/customers/by_status/` | Customer segmentation | `Case/When`, grouping |

#### Orders
| Endpoint | Description | ORM Features |
|----------|-------------|--------------|
| `/api/orders/statistics/` | Order statistics | Multiple aggregations |
| `/api/orders/daily_trends/` | Daily order trends | `TruncDate`, grouping |
| `/api/orders/monthly_trends/` | Monthly trends | `TruncMonth`, grouping |
| `/api/orders/by_status_summary/` | Status breakdown | `values()` aggregation |
| `/api/orders/high_value_orders/` | High-value orders | Threshold filtering |

#### Dashboard
| Endpoint | Description | ORM Features |
|----------|-------------|--------------|
| `/api/dashboard/overview/` | Complete dashboard | Complex multi-model aggregations |
| `/api/dashboard/revenue_analysis/` | Revenue analytics | `ExtractYear/Month`, `F expressions` |
| `/api/dashboard/inventory_status/` | Inventory insights | Stock value calculations |
| `/api/dashboard/customer_insights/` | Customer behavior | LTV analysis, acquisition trends |

## Advanced ORM Features Demonstrated

### Query Optimization
```python
# Avoid N+1 queries with select_related and prefetch_related
queryset = Order.objects.select_related('customer__user')\
                        .prefetch_related('items__product')
```

### Complex Aggregations with Filters
```python
# Count orders by status
Customer.objects.annotate(
    total_orders=Count('orders'),
    delivered_orders=Count('orders', filter=Q(orders__status='delivered')),
    total_spent=Sum('orders__total_amount', filter=Q(orders__status='delivered'))
)
```

### F Expressions for Calculations
```python
# Calculate profit margin dynamically
Product.objects.annotate(
    profit_margin=Round((F('price') - F('cost')) / F('price') * 100, 2),
    potential_profit=F('stock') * (F('price') - F('cost'))
)
```

### Subqueries and Exists
```python
# Find products that have never been ordered
ordered_products = OrderItem.objects.filter(product=OuterRef('pk'))
Product.objects.annotate(has_orders=Exists(ordered_products))\
               .filter(has_orders=False)
```

### Conditional Expressions
```python
# Categorize products by price range
Product.objects.annotate(
    price_category=Case(
        When(price__lt=50, then=Value('Budget')),
        When(price__lt=200, then=Value('Mid-range')),
        When(price__lt=500, then=Value('Premium')),
        default=Value('Luxury')
    )
).values('price_category').annotate(count=Count('id'))
```

### Date Truncation for Trends
```python
# Monthly revenue trends
Order.objects.filter(status='delivered')\
    .annotate(month=TruncMonth('created_at'))\
    .values('month')\
    .annotate(
        order_count=Count('id'),
        total_revenue=Sum('total_amount'),
        avg_order_value=Avg('total_amount')
    )
```

## Setup

### Prerequisites
- Python 3.10+
- pip

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd Django-Advance-ORM

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Generate test data
python manage.py generate_test_data --categories=15 --products=100 --customers=50 --orders=200

# Run development server
python manage.py runserver
```

### Access Points

| URL | Description |
|-----|-------------|
| http://localhost:8000/api/ | API Root |
| http://localhost:8000/admin/ | Django Admin Panel |
| http://localhost:8000/api/docs/ | Swagger Documentation |
| http://localhost:8000/api/redoc/ | ReDoc Documentation |

## Example Queries

### Get Top 5 Selling Products
```bash
curl http://localhost:8000/api/products/top_sellers/
```

### Get Customer Analysis
```bash
curl http://localhost:8000/api/customers/{id}/analysis/
```

### Get Dashboard Overview
```bash
curl http://localhost:8000/api/dashboard/overview/
```

### Filter Products by Price Range
```bash
curl "http://localhost:8000/api/products/?min_price=100&max_price=500"
```

## Key Learnings

This project demonstrates:

1. **Performance Optimization** - Using `select_related()` and `prefetch_related()` to minimize database queries
2. **Database Indexing** - Strategic index placement on frequently queried fields
3. **Complex Aggregations** - Building analytics features using Django's aggregation framework
4. **Dynamic Calculations** - Using F expressions for database-level computations
5. **Subqueries** - Advanced filtering with subqueries and existence checks
6. **Conditional Logic** - Data categorization using Case/When expressions
7. **Time-Series Analysis** - Date truncation and extraction for trend analysis
8. **RESTful API Design** - Clean API structure with DRF ViewSets and custom actions

## License

MIT License
