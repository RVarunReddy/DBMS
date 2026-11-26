# Check-In 2

**Name:** Varun Reddy Ramreddygari
**WSU-id:** A427H423

---

## SQL Code

### Provider Table

```sql
CREATE TABLE Provider (
  provider_id INT AUTO_INCREMENT PRIMARY KEY,
  provider_name VARCHAR(100) NOT NULL,
  provider_type VARCHAR(20)
    CHECK (provider_type IN ('optical_shop','clinic')),
  address VARCHAR(200),
  phone VARCHAR(20)
);
```

**Sample Data:**

```sql
INSERT INTO Provider (provider_name, provider_type, address, phone)
VALUES
('Stanton Optics','clinic','120 Main St','555-0101'),
('Lenskart','optical_shop',NULL,NULL),
('City Eye Care','clinic','900 Park Rd','555-0103'),
('Vision Plus','optical_shop','45 Oak Ave','555-0104');
```

### CheckupVisit

```sql
CREATE TABLE CheckupVisit (
  visit_id INT AUTO_INCREMENT PRIMARY KEY,
  provider_id INT NOT NULL,
  visit_date DATE NOT NULL,
  service_type VARCHAR(20) NOT NULL
    CHECK (service_type IN
      ('routine_exam','follow_up','repair_visit','other')),
  exam_fee DECIMAL(6,2),
  service_rating INT CHECK (service_rating BETWEEN 1 AND 5),
  od_sphere DECIMAL(4,2),
  od_cylinder DECIMAL(4,2),
  od_axis INT CHECK (od_axis BETWEEN 0 AND 180),
  os_sphere DECIMAL(4,2),
  os_cylinder DECIMAL(4,2),
  os_axis INT CHECK (os_axis BETWEEN 0 AND 180),
  visit_notes TEXT,
  FOREIGN KEY (provider_id) REFERENCES Provider(provider_id)
    ON DELETE RESTRICT
);
```

**Sample Data:**

```sql
INSERT INTO CheckupVisit (provider_id, visit_date, service_type,
exam_fee, service_rating,
od_sphere, od_cylinder, od_axis, os_sphere, os_cylinder, os_axis,
visit_notes) VALUES
(1,'2025-03-10','routine_exam',85.00,5,-2.25,-0.50,180,-2.00,-0.75,10,'Annual exam'),
(1,'2025-09-15','follow_up',40.00,4,-2.25,-0.50,175,-2.00,-0.75,15,'Headaches, Rx adjusted'),
(4,'2025-11-02','repair_visit',0.00,3,NULL,NULL,NULL,NULL,NULL,NULL,'Nose pad replaced'),
(3,'2026-03-02','routine_exam',120.00,4,-2.50,-0.50,175,-2.25,-0.75,10,'Annual exam, new Rx');
```

### Glasses

```sql
CREATE TABLE Glasses (
  glasses_id INT AUTO_INCREMENT PRIMARY KEY,
  provider_id INT,
  name VARCHAR(100) NOT NULL,
  frame_material VARCHAR(50),
  price DECIMAL(6,2),
  purchase_date DATE,
  build_quality INT CHECK (build_quality BETWEEN 1 AND 5),
  comfort INT CHECK (comfort BETWEEN 1 AND 5),
  notes TEXT,
  FOREIGN KEY (provider_id) REFERENCES Provider(provider_id)
    ON DELETE SET NULL
);
```

**Sample Data:**

```sql
INSERT INTO Glasses (provider_id, name, frame_material, build_quality,
comfort, price, purchase_date, notes) VALUES
(1,'acropolis','acetate',4,5,129.00,'2025-03-20','Black frame, daily pair'),
(2,'RX5228','metal',4,4,150.00,'2025-06-01','Blue light, backup pair'),
(1,'gg0750o','metal',2,3,189.00,'2026-01-12','Gold round, bent after a month'),
(4,'RX5228','metal',4,4,135.00,'2026-02-10','office use'),
(2,'JJ E11234','titanium',5,4,210.00,'2026-05-18','Titanium slim, light and sturdy');
```

---

## Normalization

### 1NF

1NF means that each column in a table should only contain one value in each row. There should be no repeating groups (or) multiple values in a single cell, and every table must have a primary key to uniquely identify each row.

All my tables have their own primary keys: `provider_id`, `visit_id` and `glasses_id` are the primary keys for the Provider, CheckupVisit and Glasses tables respectively.

Each column contains a single value and does not contain any repeating groups. Even though eye measurements are stored in separate columns, such as `od_sphere` and `os_sphere`, this does not violate 1NF because OD and OS represent two distinct values for the right eye and left eye respectively.

The `visit_notes` and `notes` columns store regular text, which is still valid in 1NF because each column stores its content as a single value, as long as multiple structured values are not combined into one field.

So all the tables satisfy 1NF because each column contains a single value, there are no repeating groups and every table has a primary key.

### 2NF

2NF means a table should be in 1NF and have no partial dependency, which means a non-key column must not depend on only part of a composite primary key.

In my tables every primary key is a single column (`provider_id`), (`visit_id`) and (`glasses_id`). As the primary keys are not composite primary keys, partial dependency is not possible. So all the tables are already in 2NF.

### 3NF

3NF means a table should be in 2NF and have no transitive dependency, which means a non-key column must not depend on another non-key column.

**Provider table:** `provider_id -> (provider_name, provider_type, address, phone)`. Even though two providers may have the same name, they will have different addresses and phone numbers. Example: a provider may have multiple branches at different locations. So it is in 3NF.

**CheckupVisit table:** It is already in 3NF: `visit_id -> (provider_id, visit_date, service_type, exam_fee, service_rating, od_sphere, od_cylinder, od_axis, os_sphere, os_cylinder, os_axis, visit_notes)`. There are no transitive dependencies. The `service_type` does not determine `exam_fee` because the exam fee differs from one store to another, and even if I have the same `service_type` in the same store, it is considered a different visit with a different `visit_id`, as the exam fee may change from time to time.

**Glasses table:** `name -> (frame_material, build_quality, comfort)`. In this table there exists a transitive dependency, because the name, which is the model name of the glasses, can determine the material used to make it, and `build_quality` and `comfort` also depend on the model. But `price` does not depend on the model because price may change from time to time. So it is not in 3NF.

---

## Decomposition

The Glasses table is decomposed into **Glasses** and **FrameModel** tables.

- `glasses_id -> (provider_id, model_name, price, purchase_date, notes)`
- `model_name -> (frame_material, build_quality, comfort)`

The decomposition is lossless. The original glasses purchase records are safe in the Glasses table, and all the information about the model is stored in the FrameModel table. The two tables are connected using `model_name`. The model information is stored only once instead of being repeated.

---

## Final SQL Code

### Provider Table

```sql
CREATE TABLE Provider (
  provider_id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
  provider_name VARCHAR(100) NOT NULL,
  provider_type VARCHAR(20) NOT NULL
    CHECK (provider_type IN ('optical_shop','clinic')),
  address VARCHAR(200) NOT NULL,
  phone VARCHAR(20) NOT NULL,
  UNIQUE (provider_name, address)
);
```

**Sample Data:**

```sql
INSERT INTO Provider (provider_name, provider_type, address, phone)
VALUES
('Stanton Optics', 'clinic', '120 Main St', '555-0101'),
('Lenskart', 'optical_shop', '200 Market St', '555-0102'),
('City Eye Care', 'clinic', '900 Park Rd', '555-0103'),
('Vision Plus', 'optical_shop', '45 Oak Ave', '555-0104');
```

### CheckupVisit

```sql
CREATE TABLE CheckupVisit (
  visit_id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
  provider_id CHAR(36) NOT NULL,
  visit_date DATE NOT NULL,
  service_type VARCHAR(20) NOT NULL
    CHECK (service_type IN
      ('routine_exam','follow_up','repair_visit','other')),
  exam_fee DECIMAL(6,2) NOT NULL CHECK (exam_fee >= 0),
  service_rating INT CHECK (service_rating BETWEEN 1 AND 5),
  od_sphere DECIMAL(4,2),
  od_cylinder DECIMAL(4,2),
  od_axis INT CHECK (od_axis BETWEEN 0 AND 180),
  os_sphere DECIMAL(4,2),
  os_cylinder DECIMAL(4,2),
  os_axis INT CHECK (os_axis BETWEEN 0 AND 180),
  visit_notes TEXT,
  FOREIGN KEY (provider_id) REFERENCES Provider(provider_id)
    ON DELETE RESTRICT
);
```

**Sample Data:**

```sql
INSERT INTO CheckupVisit (provider_id, visit_date, service_type,
exam_fee, service_rating, od_sphere, od_cylinder, od_axis, os_sphere,
os_cylinder, os_axis, visit_notes) VALUES
((SELECT provider_id FROM Provider WHERE provider_name = 'Stanton Optics' AND address = '120 Main St'),
  '2025-03-10', 'routine_exam', 85.00, 5, -2.25, -0.50, 180, -2.00, -0.75, 10, 'Annual exam'),
((SELECT provider_id FROM Provider WHERE provider_name = 'Stanton Optics' AND address = '120 Main St'),
  '2025-09-15', 'follow_up', 40.00, 4, -2.25, -0.50, 175, -2.00, -0.75, 15, 'Headaches, Rx adjusted'),
((SELECT provider_id FROM Provider WHERE provider_name = 'Vision Plus' AND address = '45 Oak Ave'),
  '2025-11-02', 'repair_visit', 0.00, 3, NULL, NULL, NULL, NULL, NULL, NULL, 'Nose pad replaced'),
((SELECT provider_id FROM Provider WHERE provider_name = 'City Eye Care' AND address = '900 Park Rd'),
  '2026-03-02', 'routine_exam', 120.00, 4, -2.50, -0.50, 175, -2.25, -0.75, 10, 'Annual exam, new Rx');
```

### FrameModel

```sql
CREATE TABLE FrameModel (
  model_name VARCHAR(100) PRIMARY KEY,
  frame_material VARCHAR(50) NOT NULL,
  build_quality INT CHECK (build_quality BETWEEN 1 AND 5),
  comfort INT CHECK (comfort BETWEEN 1 AND 5)
);
```

**Sample Data:**

```sql
INSERT INTO FrameModel (model_name, frame_material, build_quality, comfort)
VALUES
('acropolis', 'acetate', 4, 5),
('gg0750o', 'metal', 2, 3),
('RX5228', 'metal', 4, 4),
('JJ E11234', 'titanium', 5, 4);
```

### Glasses

```sql
CREATE TABLE Glasses (
  glasses_id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
  provider_id CHAR(36) NOT NULL,
  model_name VARCHAR(100) NOT NULL,
  price DECIMAL(6,2) NOT NULL CHECK (price >= 0),
  purchase_date DATE NOT NULL,
  notes TEXT,
  FOREIGN KEY (provider_id) REFERENCES Provider(provider_id)
    ON DELETE RESTRICT,
  FOREIGN KEY (model_name) REFERENCES FrameModel(model_name)
    ON DELETE RESTRICT
);
```

**Sample Data:**

```sql
INSERT INTO Glasses (provider_id, model_name, price, purchase_date, notes) VALUES
((SELECT provider_id FROM Provider WHERE provider_name = 'Stanton Optics' AND address = '120 Main St'),
  'acropolis', 129.00, '2025-03-20', 'Black frame, daily pair'),
((SELECT provider_id FROM Provider WHERE provider_name = 'Lenskart' AND address = '200 Market St'),
  'RX5228', 150.00, '2025-06-01', 'Blue light, backup pair'),
((SELECT provider_id FROM Provider WHERE provider_name = 'Stanton Optics' AND address = '120 Main St'),
  'gg0750o', 189.00, '2026-01-12', 'Gold round, bent after a month'),
((SELECT provider_id FROM Provider WHERE provider_name = 'Vision Plus' AND address = '45 Oak Ave'),
  'RX5228', 135.00, '2026-02-10', 'office use'),
((SELECT provider_id FROM Provider WHERE provider_name = 'Lenskart' AND address = '200 Market St'),
  'JJ E11234', 210.00, '2026-05-18', 'Titanium slim, light and sturdy');
```

---

## Queries

**To get the checkups with exam fee less than 100:**

```sql
SELECT provider_name, visit_date, service_type, exam_fee
FROM Provider JOIN CheckupVisit USING (provider_id)
WHERE exam_fee < 100;
```

**To check average quality and price per provider:**

```sql
SELECT provider_id, provider_name,
  AVG(build_quality) AS avg_quality,
  AVG(price) AS avg_price
FROM Provider
JOIN Glasses USING (provider_id)
JOIN FrameModel USING (model_name)
GROUP BY provider_id, provider_name;
```

---

## Dependencies Tested

- **service_type -> exam_fee:** `exam_fee` may differ from store to store, may change in the same store from time to time, and also varies based on location. **No dependency.**
- **provider_name -> address:** There may be several branches of a clinic at different locations. **No dependency.**
- **model_name -> price:** The price may change from time to time and also from place to place. **No dependency.**

---

## Anomalies

### Update Anomaly

If I want to change the `build_quality` or `comfort` of a model, I have to update it in multiple rows, depending on how many times I have bought that model.

**Resolve:** In the new schema all the model information is in a separate table, so I need to change `build_quality` or `comfort` in only one row.

### Insertion Anomaly

If the user wants to add a new frame model they are considering buying in the future, they also have to enter the purchase details, which are not yet available.

**Resolve:** Now that FrameModel and Glasses are separate tables, it is not mandatory to enter purchase details to add a new frame to the table.

### Deletion Anomaly

If the user wants to delete a pair of glasses which no longer exists from the table, then along with that they also have to delete the model information.

**Resolve:** Deleting a pair of glasses never deletes the model information, as the model information and purchase details are stored in separate tables.

---

## Troubleshooting Process

- I started with separate tables for Provider, CheckupVisit and Glasses. Then I thought about the columns for these tables that would be useful for my application. In this process, I added the `notes` columns for the visits and glasses tables, so that the user can enter extra details about the visits (or) glasses.
- I used different sample data to test my tables, through which I found a dependency between `model_name`, `frame_material`, `build_quality` and `comfort`. I also made a few attributes, like `exam_fee` and `price`, required.
- After going through the sample data, I made a few attributes NOT NULL, like `exam_fee` and the price of glasses. If they are free, the user can enter zero.
- To protect data from being deleted, I used `ON DELETE RESTRICT`: if a user wants to delete a provider that has visits or glasses purchases recorded, the deletion is not possible.
