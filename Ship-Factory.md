To consume the Factory use this.

`[SerializeField] private ShipConfiguration shipConfiguration;`

`[SerializeField] private ShipId shipId;`

`ShipFactory factory = new ShipFactory(Instantiate(shipConfiguration));`

`ShipBuilder shipBuilder = factory.Create(shipId.Id)`

ref
https://thepowerups-learning.com/patrones-de-diseno-factory-method/