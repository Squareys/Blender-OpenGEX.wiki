Physics properties (only game physics properties are supported) are exported to something like this in ogex:
```
Extension (applic = "Blender", type = "PhysicsMaterial")
{
	Extension (applic = "Blender", type = "PM/type")
	{
		string {"STATIC"}
	}
	Extension (applic = "Blender", type = "PM/shape")
	{
		Extension (applic = "Blender", type = "TriangleMeshShape")
		{
			ref {$geometry1}
			Extension (applic = "Blender", type = "PM/margin")
			{
				float {0.04}
			}
		}
	}
}
```

# PhysicsMaterial

This extension contains all attributes of a physics object. Only objects will contain this extension structure.

## PM/type

PM is short for physics material. `type` here means the "physics type" and only contains a string which can be one of: (from the Blender Python API documentation)
* `NO_COLLISION` No Collision, Disable collision for this object.
* `STATIC` Static, Stationary object.
* `DYNAMIC` Dynamic, Linear physics.
* `RIGID_BODY` Rigid Body, Linear and angular physics.
* `SOFT_BODY` Soft Body, Soft body.
* `OCCLUDER` Occluder, Occluder for optimizing scene rendering.
* `SENSOR` Sensor, Collision Sensor, detects static and dynamic objects but not the other collision sensor objects.
* `NAVMESH` Navigation Mesh, Navigation mesh.
* `CHARACTER` Character, Simple kinematic physics appropriate for game characters.

### PM/shape

Collision shape of this physics object. Will only exist if the type is neither `OCCLUDER` or `NAVMESH`. Contains one extension substructure of the following:
* `BoxShape` specified by a float array of size 3 for the half extents.
* `SphereShape` specified by a float array of size 3 for the half extents.
* `CylinderShape` specified by a float array of size 3 for the half extents.
* `ConeShape` specified by a float array of size 3 for the half extents.
* `ConvexHullShape` specified by a `ref` to the objects geometry.
* `TriangleMeshShape` specified by a `ref` to the objects geometry.
* `CapsuleShape` specified by a float array of size 3 for the half extents.

In addition to the above, the individual specific shape will also contain a `PM/margin` extension structure containing exactly one shape primitive which represents the collision margin for the shape.