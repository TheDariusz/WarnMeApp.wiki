Many to many Hibernate mapping with dictionary type table:
[problem schema](https://1drv.ms/u/s!AjSV788B4Vy4hdIicbpnmNq8dBoDGw?e=XT07SV)

Code of entities that I unsuccessfully tested:
```java
@Entity(name = "meteo_alert")
public class MeteoAlertEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private int level;

    @ManyToMany(fetch = FetchType.LAZY, cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(name = "meteoalert_meteoalertcategory",
            joinColumns = @JoinColumn(name="alert_id"),
            inverseJoinColumns = @JoinColumn(name = "category_id"))
    private Set<MeteoAlertCategoryEntity> categories;
	
	private String creationDate;

    @Column(length = 999)
    private String description;

    private String externalId;

    private String media;

    @OneToOne(optional = false, cascade = CascadeType.ALL)
    @JoinColumn(name = "alert_origin_id", referencedColumnName = "id")
    private MeteoAlertOriginEntity meteoAlertOriginEntity;
```

```java
@Entity(name = "meteo_alert_category")
public class MeteoAlertCategoryEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    @ManyToMany( mappedBy = "categories")
    private Set<MeteoAlertEntity> meteoAlertEntity;
```