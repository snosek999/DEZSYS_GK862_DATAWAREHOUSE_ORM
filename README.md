# DEZSYS_GK81_WAREHOUSE_ORM

**Sebastian Nosek – 4CHIT**

## Lösungsweg

## Schritt 1 – MySQL Datenbank erstellen und mit IntelliJ verbinden

Für diese Aufgabe wurde MySQL nicht lokal installiert, sondern über Docker verwendet.

Zuerst wurde ein MySQL Docker Container gestartet:

```bash
docker run --name mysql-warehouse \
-e MYSQL_ROOT_PASSWORD=root \
-e MYSQL_DATABASE=example \
-p 3306:3306 \
-d mysql:8
```

Danach wurde überprüft, ob der Container läuft:

```bash
docker ps
```

Die Datenbank heißt:

```text
example
```

Danach wurde die Datei `application.properties` angepasst.

```properties
spring.application.name=warehouse-orm
spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://localhost:3306/example
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.show-sql=true
```

Die Datei liegt unter:

```text
src/main/resources/application.properties
```

In IntelliJ wurde anschließend die Datenbankverbindung mit folgenden Daten eingerichtet:

```text
Host: localhost
Port: 3306
User: root
Password: root
Database: example
```

Zum Testen der Verbindung wurde zuerst das User-Beispiel verwendet.

```bash
curl -X POST "http://localhost:8080/demo/add" \
-d "name=John" \
-d "email=john@example.com"
```

Danach wurden alle User abgefragt:

```bash
curl http://localhost:8080/demo/all
```

Ausgabe:

```json
[
  {
    "id": 1,
    "name": "John",
    "email": "john@example.com"
  }
]
```

Die Datenbankverbindung funktioniert, da die Daten korrekt gespeichert und wieder zurückgegeben wurden.

---

## Schritt 2 – Fehlende Klassen und Methoden ergänzen

Für die Data-Warehouse-Anwendung wurden zwei neue Entity-Klassen erstellt:

- `WarehouseData`
- `ProductData`

Zwischen diesen beiden Klassen wurde eine Beziehung erstellt.

Ein Warehouse kann mehrere Produkte enthalten.  
Ein Produkt gehört zu genau einem Warehouse.

---

## WarehouseData

```java
@Entity
public class WarehouseData {

    @Id
    private String warehouseID;

    private String warehouseName;
    private String warehouseAddress;
    private String warehousePostalCode;
    private String warehouseCity;

    @OneToMany(mappedBy = "warehouseData", cascade = CascadeType.ALL)
    private List<ProductData> products;

    // Getter & Setter
}
```

Die Attribute wurden aus der vorgegebenen Datenstruktur übernommen.

Die Annotation `@OneToMany` gibt an, dass ein Warehouse mehrere Produkte besitzen kann.

---

## ProductData

```java
@Entity
public class ProductData {

    @Id
    private String productID;

    private String productName;
    private String productCategory;
    private int productQuantity;
    private String productUnit;

    @ManyToOne
    @JoinColumn(name = "warehouse_id")
    @JsonProperty(access = JsonProperty.Access.WRITE_ONLY)
    private WarehouseData warehouseData;

    // Getter & Setter
}
```

Die Klasse `ProductData` enthält die Produktinformationen.

Die Annotation `@ManyToOne` gibt an, dass mehrere Produkte einem Warehouse zugeordnet werden können.

Mit `@JoinColumn` wird der Fremdschlüssel in der Datenbank erstellt.

`@JsonProperty(access = JsonProperty.Access.WRITE_ONLY)` wurde verwendet, damit bei der JSON-Ausgabe keine Endlosschleife entsteht.

---

## Repositories

Für beide Entity-Klassen wurde ein Repository erstellt.

```java
public interface WarehouseRepository extends CrudRepository<WarehouseData, String> {
}
```

```java
public interface ProductRepository extends CrudRepository<ProductData, String> {
}
```

Die Repositories erweitern `CrudRepository`.  
Dadurch stehen wichtige Methoden wie `save()`, `findAll()`, `findById()` und `deleteById()` automatisch zur Verfügung.

---

## Schritt 3 – Neue Endpoints im Controller erstellen

Im Controller wurden neue Endpoints für Warehouses und Products erstellt.

## Warehouse speichern

```java
@PostMapping("/warehouse")
public @ResponseBody String addWarehouse(@RequestBody WarehouseData w) {
    warehouseRepository.save(w);
    return "Warehouse saved";
}
```

Mit diesem Endpoint kann ein neues Warehouse erstellt und in der Datenbank gespeichert werden.

---

## Alle Warehouses anzeigen

```java
@GetMapping("/warehouses")
public @ResponseBody Iterable<WarehouseData> getWarehouses() {
    return warehouseRepository.findAll();
}
```

Dieser Endpoint gibt alle gespeicherten Warehouses zurück.

---

## Produkt speichern

```java
@PostMapping("/product")
public @ResponseBody String addProduct(@RequestBody ProductData p) {

    if (p.getWarehouseData() == null || p.getWarehouseData().getWarehouseID() == null) {
        return "Fehler: Kein Warehouse angegeben!";
    }

    String wID = p.getWarehouseData().getWarehouseID();

    WarehouseData w = warehouseRepository.findById(wID).orElse(null);

    if (w == null) {
        return "Fehler: Warehouse mit ID " + wID + " existiert nicht!";
    }

    p.setWarehouseData(w);
    productRepository.save(p);

    return "Produkt " + p.getProductID() + " erfolgreich zu Warehouse " + wID + " hinzugefügt!";
}
```

Mit diesem Endpoint wird ein Produkt erstellt und einem vorhandenen Warehouse zugeordnet.

---

## Alle Produkte anzeigen

```java
@GetMapping("/products")
public @ResponseBody Iterable<ProductData> getProducts() {
    return productRepository.findAll();
}
```

Dieser Endpoint gibt alle gespeicherten Produkte zurück.

---

## Schritt 4 – Testen

Zuerst wurden zwei Warehouses erstellt.

## Warehouse 001 erstellen

```bash
curl -X POST http://localhost:8080/demo/warehouse \
-H "Content-Type: application/json" \
-d '{
  "warehouseID":"001",
  "warehouseName":"Linz Bahnhof",
  "warehouseAddress":"Bahnhofsstrasse 27/9",
  "warehousePostalCode":"4020",
  "warehouseCity":"Linz"
}'
```

## Warehouse 002 erstellen

```bash
curl -X POST http://localhost:8080/demo/warehouse \
-H "Content-Type: application/json" \
-d '{
  "warehouseID":"002",
  "warehouseName":"Graz Zentrum",
  "warehouseAddress":"Hauptstrasse 10",
  "warehousePostalCode":"8010",
  "warehouseCity":"Graz"
}'
```

Danach wurden Produkte eingefügt.

## Produkte für Warehouse 001

```bash
curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P101","productName":"Apfelsaft","productCategory":"Getraenk","productQuantity":500,"productUnit":"Liter","warehouseData":{"warehouseID":"001"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P102","productName":"Bananen","productCategory":"Obst","productQuantity":200,"productUnit":"kg","warehouseData":{"warehouseID":"001"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P103","productName":"Vollkornbrot","productCategory":"Backwaren","productQuantity":50,"productUnit":"Stk","warehouseData":{"warehouseID":"001"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P104","productName":"Bio Milch","productCategory":"Molkerei","productQuantity":300,"productUnit":"Liter","warehouseData":{"warehouseID":"001"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P105","productName":"Freilandeier","productCategory":"Molkerei","productQuantity":1000,"productUnit":"Stk","warehouseData":{"warehouseID":"001"}}'
```

## Produkte für Warehouse 002

```bash
curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P201","productName":"Vorschlaghammer","productCategory":"Werkzeug","productQuantity":20,"productUnit":"Stk","warehouseData":{"warehouseID":"002"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P202","productName":"Kombizange","productCategory":"Werkzeug","productQuantity":15,"productUnit":"Stk","warehouseData":{"warehouseID":"002"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P203","productName":"Holzschrauben","productCategory":"Zubehoer","productQuantity":5000,"productUnit":"Pkg","warehouseData":{"warehouseID":"002"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P204","productName":"Schlagbohrer","productCategory":"Elektrowerkzeug","productQuantity":10,"productUnit":"Stk","warehouseData":{"warehouseID":"002"}}'

curl -X POST http://localhost:8080/demo/product \
-H "Content-Type: application/json" \
-d '{"productID":"P205","productName":"Schleifpapier P120","productCategory":"Zubehoer","productQuantity":100,"productUnit":"Blatt","warehouseData":{"warehouseID":"002"}}'
```

---

## Daten überprüfen

Alle Produkte anzeigen:

```bash
curl http://localhost:8080/demo/products
```

Beispielausgabe:

```json
[
  {
    "productID": "P101",
    "productName": "Apfelsaft",
    "productCategory": "Getraenk",
    "productQuantity": 500,
    "productUnit": "Liter"
  }
]
```

Alle Warehouses anzeigen:

```bash
curl http://localhost:8080/demo/warehouses
```

Beispielausgabe:

```json
[
  {
    "warehouseID": "001",
    "warehouseName": "Linz Bahnhof",
    "warehouseAddress": "Bahnhofsstrasse 27/9",
    "warehousePostalCode": "4020",
    "warehouseCity": "Linz",
    "products": [
      {
        "productID": "P101",
        "productName": "Apfelsaft",
        "productCategory": "Getraenk",
        "productQuantity": 500,
        "productUnit": "Liter"
      }
    ]
  }
]
```

Die Daten wurden korrekt gespeichert und die Beziehung zwischen Warehouse und Product funktioniert.

---

# Aufgetretene Probleme

## MySQL war nicht lokal installiert

Beim Verbinden mit MySQL kam zuerst ein Verbindungsfehler.  
Da MySQL lokal nicht installiert war, wurde ein MySQL Docker Container verwendet.

---

## curl.exe funktioniert auf macOS nicht

Der Befehl aus der Angabe verwendet:

```bash
curl.exe
```

Dieser Befehl funktioniert nur unter Windows.

Auf macOS muss stattdessen verwendet werden:

```bash
curl
```

---

## Java-Version war zu neu

Anfangs wurde Java 25 verwendet. Dadurch kam folgender Fehler:

```text
Unsupported class file major version 69
```

Das Problem wurde gelöst, indem in IntelliJ eine ältere Java-Version verwendet wurde.

---

## Fehlender GET-Endpoint

Beim Testen von:

```bash
curl http://localhost:8080/demo/products
```

kam zuerst:

```text
404 Not Found
```

Der Grund war, dass der GET-Endpoint noch nicht im Controller vorhanden war.

Das Problem wurde durch folgenden Code gelöst:

```java
@GetMapping("/products")
public @ResponseBody Iterable<ProductData> getProducts() {
    return productRepository.findAll();
}
```

---

# Questions

## What is ORM and how is JPA used?

ORM (Object Relational Mapping) is a technique that maps object-oriented classes to relational database tables.

JPA (Jakarta Persistence API) is used in Java applications to simplify database access.  
It uses annotations such as `@Entity`, `@Id`, `@OneToMany`, and `@ManyToOne` to define tables and relationships between entities.

---

## What is the application.properties used for and where must it be stored?

The `application.properties` file stores configuration settings for the Spring Boot application.

Typical settings include:

- database URL
- database username
- database password
- Hibernate configuration

The file must be stored inside:

```text
src/main/resources/
```

---

## Which annotations are frequently used for entity types? Which key points must be observed?

Common JPA annotations:


Important points:

- every entity requires a primary key
- relationships between entities must be mapped correctly
- recursive JSON loops should be avoided
- foreign keys should be defined properly

---

## What methods do you need for CRUD operations?

Important CRUD methods provided by `CrudRepository` are:

Explanation:

- `save()` creates or updates records
- `findAll()` returns all records
- `findById()` returns one specific record
- `deleteById()` deletes one specific record

---

# Links

- Object Relational Mapping Data Access:  
  https://docs.spring.io/spring-framework/reference/data-access/orm.html

- Accessing data with MySQL:  
  https://spring.io/guides/gs/accessing-data-mysql

- Accessing Data with JPA:  
  https://spring.io/guides/gs/accessing-data-jpa

- CrudRepository:  
  https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/CrudRepository.html