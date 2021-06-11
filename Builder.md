To consume the Builder use this

```
ShipBuilder shipBuilder = factory.Create(shipConfigurationLocal.ShipId.Id)
                           .WithPosition(spawnLocation.position)
                           .WithRotation(spawnLocation.rotation)
                           .WithTypeOfInput(TypeOfInput.MachineInput)
                           .WithShipConfiguration(shipConfigurationLocal)
                           .WithPrefabProjectile(shipConfigurationLocal.ProjectileId)
                           .WithCurve(shipConfigurationLocal.Curve);
```

`ShipControllerMediator enemiShip = shipBuilder.Build();`

Ref
https://thepowerups-learning.com/patrones-de-diseno-builder/