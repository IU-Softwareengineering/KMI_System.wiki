# ORM Dokumentation

## Was ist ein ORM und wieso nutzt man es?
Object-Relational Mapping (ORM) ist eine Technik, um Daten zwischen objektorientierten Programmiersprachen und relationalen Datenbanken zu konvertieren. Es ermöglicht Entwicklern, Datenbankoperationen durchzuführen, ohne direkten SQL-Code schreiben zu müssen. Dadurch wird der Code sauberer, wartbarer und sicherer vor SQL-Injection-Angriffen.

## 1. Datenbankverbindung konfigurieren
Tragt euren Nutzernamen und Ihr Passwort in die `DatabaseConnection` Klasse ein, um die Verbindung zur Datenbank herzustellen.

```java
public class DatabaseConnection {
    private String username = "yourUsername";
    private String password = "yourPassword";
}
```

## 2. Entity-Klassen erstellen

Für jede Datenbank-Entität wird eine Entity-Klasse erstellt. Diese Klasse nutzt folgende Annotationen:

- `@Entity(tableName = "kunde")`: Markiert die Klasse als Datenbank-Entität und weist auf die entsprechende Tabelle hin.
- `@Id`: Kennzeichnet das Primärschlüssel-Feld.
- `@Column(name = "name")`: Weist auf die entsprechende Spalte in der Datenbank hin.
- `@JoinColumn(name = "adresse", referencedColumnName = "id")`: Verknüpft das Attribut mit einer anderen Tabelle durch eine Fremdschlüsselbeziehung.

### Beispielklasse

```java
@Entity(tableName = "kunde")
public class KundeEntity {

    @Id
    private int id;

    @Column(name = "name")
    private String name;

    @JoinColumn(name = "adresse", referencedColumnName = "id")
    private AdresseEntity adresse;

    // Getter und Setter
}
```

## 3. Repository-Interface erstellen

Für jede Entität wird ein Repository-Interface erstellt. Dieses Interface dient als Abstraktionsebene für Datenbankoperationen und ermöglicht es, CRUD-Operationen (Create, Read, Update, Delete) durchzuführen.

```java
public interface KundeRepository extends Repository<KundeEntity, Integer> {
}
```

## 4. Verwendung des Repositorys

Um Daten zu manipulieren, wird eine Instanz des Repositories erstellt.

```java
KundeRepository kundeRepository = RepositoryProxy.newInstance(KundeRepository.class);
```

## 5. Standardmethoden im Repository

Das Repository bietet folgende Standardmethoden an:

- `insert(T entity)`: Fügt eine neue Entität in die Datenbank ein.
- `findById(ID id)`: Findet eine Entität anhand ihrer ID.
- `findAll()`: Gibt alle Entitäten zurück.
- `update(T entity)`: Aktualisiert eine bestehende Entität.
- `delete(ID id)`: Löscht eine Entität anhand ihrer ID.

### Hilfsmethoden
Um WHERE Bedingungen oder JOIN Anweisungen manuell benutzten zu können, gibt es `.where()` und `.join()` Methoden. Diese können bei allen `find...()` Methoden benutzt werden.

### Beispiel: Einfache Abfrage

```java
KundeEntity kundeEntity = kundeRepository.findById(2).findOne();
```

### Beispiel: Einfügen einer neuen Entität

```java
KundeEntity kundeEntity = new KundeEntity();
kundeEntity.setName("Kunde");
kundeRepository.insert(kundeEntity);
```

### Beispiel: Find mit where
```java
AdresseEntity adresseEntity = adresseRepository.findAll().where("stadt", "Berlin");
```

## 6. Verwendung von Java Dynamic Proxy

Das ORM nutzt Java Dynamic Proxy, um Interface-Methoden in funktionierende Methoden umzuwandeln. Definiere dazu eine Methode im jeweiligen Interface:

```java
public interface KundeRepository extends Repository<KundeEntity, Integer> {
    public KundeEntity findByName(String name);
}
```

Nun kannst du Kunden anhand des Namens finden:

```java
KundeEntity kundeEntity = kundeRepository.findByName("Kunde");
```
