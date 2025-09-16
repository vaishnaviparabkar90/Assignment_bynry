# Assignment_Bynry
## PART 1: Code Review & Debugging 

### -Identify Issues in the Provided Code
#### 1.Missing SKU Uniqueness Check
Problem: The code does not check if the sku already exists, leading to database constraint errors when inserting duplicates.
#### 2.Missing Validation
-Required fields are assumed to be present.

-Price may not be a valid decimal.

-Initial quantity may be missing or invalid.
#### 3.. Duplicate Commits

-db.session.commit() is called twice unnecessarily.

-Problem: It introduces the possibility of PARTial transactions. If the second commit fails, the product remains but the inventory does not, leading to inconsistent state.

#### 4.Incorrect Product Model Usage
```
product = Product(
    name=data['name'],
    sku=data['sku'],
    price=data['price'],
    warehouse_id=data['warehouse_id']
)
```
Problem: The Product model should not have a warehouse_id field. A product exists independently and can be in multiple warehouses via the Inventory table.

### –Issue	Impact in Production

#### -Incorrect warehouse_id in Product	
The schema doesn't support this would fail or lead to improper data modeling
#### Missing SKU check	Duplicate 
SKUs would violate constraints or cause undefined behavior 
#### Inventory handling assumes one warehouse
Products can't exist in multiple warehouses; breaks business logic
#### Multiple commits	
PARTial data could be saved, corrupting database state Missing validations	Bad or incomplete data would be accepted, leading to errors downstream

## Corrected Code
```
@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.get_json()

    # Validate required fields
    required_fields = ['name', 'sku', 'price', 'warehouses']
    for field in required_fields:
        if field not in data:
            return jsonify({"error": f"Missing required field: {field}"}), 400

    name = data['name'].strip()
    sku = data['sku'].strip()
    price = data['price']
    warehouses = data['warehouses']  # Expecting a list of dicts with warehouse_id and initial_quantity

    # Validate price
    try:
        price = float(price)
    except ValueError:
        return jsonify({"error": "Invalid price format"}), 400

    # Validate warehouses list
    if not isinstance(warehouses, list) or len(warehouses) == 0:
        return jsonify({"error": "Warehouses must be a non-empty list"}), 400

    # Check if SKU already exists
    if Product.query.filter_by(sku=sku).first():
        return jsonify({"error": "SKU already exists"}), 400

    try:
        # Create product
        product = Product(name=name, sku=sku, price=price)
        db.session.add(product)
        db.session.flush()  # Get product.id before commit

        # Create inventory records
        for wh in warehouses:
            warehouse_id = wh.get('warehouse_id')
            initial_quantity = wh.get('initial_quantity', 0)

            if warehouse_id is None:
                raise ValueError("warehouse_id is required for each warehouse entry")
            inventory = Inventory(product_id=product.id, warehouse_id=warehouse_id, quantity=initial_quantity)
            db.session.add(inventory)
        db.session.commit()
        
    except IntegrityError as e:
        db.session.rollback()
        return jsonify({"error": "Database error", "details": str(e)}), 500
    except ValueError as e:
        db.session.rollback()
        return jsonify({"error": "Validation error", "details": str(e)}), 400
    except Exception as e:
        db.session.rollback()
        return jsonify({"error": "Unexpected error", "details": str(e)}), 500
    return jsonify({"message": "Product created successfully", "product_id": product.id}), 201
```

## PART 2: Database Design
### 1. Companies
A company owns warehouses and engages with suppliers.
```
CREATE TABLE companies (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL UNIQUE,
    address TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 2.Warehouses
Warehouses belong to companies and hold inventory.
```
CREATE TABLE warehouses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    company_id INT NOT NULL,
    name VARCHAR(255) NOT NULL,
    location TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (company_id) REFERENCES companies(id) ON DELETE CASCADE
);
```

### 3.Products
Products are the items that can be stored, sold, or bundled.
```
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) NOT NULL UNIQUE,
    price DECIMAL(12,2),
    is_bundle BOOLEAN DEFAULT FALSE,
    description TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
 ```

### 4.Inventory
Stores quantities of products in warehouses.
```
CREATE TABLE inventory (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    warehouse_id INT NOT NULL,
    quantity INT DEFAULT 0 CHECK (quantity >= 0),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE (product_id, warehouse_id),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(id) ON DELETE CASCADE
);
```

### 5. Suppliers
Stores supplier information.
```
CREATE TABLE suppliers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    phone VARCHAR(50),
    address TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 6. Inventory Changes

Tracks stock adjustments (e.g., sales, restocks).
```
CREATE TABLE inventory_changes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    inventory_id INT NOT NULL,
    change_type ENUM('stock_in','stock_out','adjustment') NOT NULL,
    change_amount INT NOT NULL,
    changed_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    note TEXT,
    FOREIGN KEY (inventory_id) REFERENCES inventory(id) ON DELETE CASCADE
);
```

### 7. Supplier–Product Relationships

Suppliers provide products.
```
CREATE TABLE supplier_products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    supplier_id INT NOT NULL,
    product_id INT NOT NULL,
    price DECIMAL(12,2),
    lead_time_days INT,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    UNIQUE (supplier_id, product_id)
);
```
### 8. Bundled Products

Links bundled products to their components.
```
CREATE TABLE product_bundles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    bundle_id INT NOT NULL,
    component_product_id INT NOT NULL,
    quantity INT DEFAULT 1 CHECK (quantity > 0),
    FOREIGN KEY (bundle_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (component_product_id) REFERENCES products(id) ON DELETE CASCADE,
    UNIQUE (bundle_id, component_product_id)
);
```

## PART 3:API Implementation

### Assumptions

**Schema (simplified for this endpoint):**

-products(id, name, sku, product_type_id)

-warehouses(id, name, company_id)

-inventory(product_id, warehouse_id, quantity)

-suppliers(id, name, contact_email)

-supplier_products(product_id, supplier_id)

-sales(product_id, warehouse_id, sale_date)

Low stock threshold is stored in a product_types table:

-product_types(id, name, low_stock_threshold)

“Recent sales activity” is defined as at least one sale in the last 30 days.

Days until stockout = current_stock / average_daily_sales. For simplicity, we assume 1 sale per day if recent sales exist.

### Code:
```
app.get('/api/companies/:company_id/alerts/low-stock', async (req, res) => {
    const companyId = req.params.company_id;

    try {
        const connection = await mysql.createConnection(dbConfig);

        // Raw SQL query to find low-stock products with recent sales
        const [rows] = await connection.execute(`
            SELECT 
                p.id AS product_id,
                p.name AS product_name,
                p.sku,
                w.id AS warehouse_id,
                w.name AS warehouse_name,
                i.quantity AS current_stock,
                pt.low_stock_threshold AS threshold,
                FLOOR(i.quantity / GREATEST(SUM(sales_count),1)) AS days_until_stockout,
                s.id AS supplier_id,
                s.name AS supplier_name,
                s.contact_email AS supplier_email
            FROM products p
            JOIN product_types pt ON p.product_type_id = pt.id
            JOIN inventory i ON p.id = i.product_id
            JOIN warehouses w ON i.warehouse_id = w.id
            JOIN supplier_products sp ON sp.product_id = p.id
            JOIN suppliers s ON sp.supplier_id = s.id
            LEFT JOIN (
                SELECT product_id, warehouse_id, COUNT(*) AS sales_count
                FROM sales
                WHERE sale_date >= DATE_SUB(NOW(), INTERVAL 30 DAY)
                GROUP BY product_id, warehouse_id
            ) recent_sales ON recent_sales.product_id = p.id AND recent_sales.warehouse_id = w.id
            WHERE w.company_id = ? AND i.quantity <= pt.low_stock_threshold
            ORDER BY i.quantity ASC
        `, [companyId]);

        // Format response
        const alerts = rows.map(row => ({
            product_id: row.product_id,
            product_name: row.product_name,
            sku: row.sku,
            warehouse_id: row.warehouse_id,
            warehouse_name: row.warehouse_name,
            current_stock: row.current_stock,
            threshold: row.threshold,
            days_until_stockout: row.days_until_stockout,
            supplier: {
                id: row.supplier_id,
                name: row.supplier_name,
                contact_email: row.supplier_email
            }
        }));

        res.json({ alerts, total_alerts: alerts.length });

        await connection.end();
    } catch (err) {
        console.error(err);
        res.status(500).json({ error: "Server error", details: err.message });
    }
});
```

