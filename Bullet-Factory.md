To consume the Factory use this

`[SerializeField] private FactoryProjectilesConfiguration factoryProjectilesConfiguration;`

`private FactoryProjectiles factoryProjectiles;`

`factoryProjectiles = new FactoryProjectiles(Instantiate(factoryProjectilesConfiguration));`

`Projectile projectile = factoryProjectiles.Create(concurrentProjectil.Id, transformToPointShoot.position, transformToPointShoot.rotation);`

Ref https://thepowerups-learning.com/patrones-de-diseno-factory-method/