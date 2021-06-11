For consumer The Factory use this

`[SerializeField] private ShipConfiguration shipConfiguration;`

`[SerializeField] private ShipId shipId;`

`ShipFactory factory = new ShipFactory(Instantiate(shipConfiguration));`

`ShipBuilder shipBuilder = factory.Create(shipId.Id)`