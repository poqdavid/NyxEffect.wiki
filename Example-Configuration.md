### Example Particle Effects

```json
[
	{
		"EffectsData": {
			"name": "Wing",
			"id": "wing",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:redstone_dust;Color{red=0, green=128, blue=0}"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.8,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:redstone_dust;Color{red=0, green=0, blue=255}"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.6,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:redstone_dust;Color{red=255, green=0, blue=0}"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.4,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:redstone_dust;Color{red=139, green=0, blue=139}"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -0.2,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:redstone_dust;Color{red=0, green=255, blue=0}"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -0.2,
						"z": 0.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Fire",
			"id": "fire",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:mobspawner_flames"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -0.1,
						"z": 0.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Magic",
			"id": "magic",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:instant_spell"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.1,
						"z": 0.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Smoke",
			"id": "smoke",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:smoke"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.1,
						"z": 0.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Heart",
			"id": "heart",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:heart"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.1,
						"z": 0.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Pearl",
			"id": "pearl",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:ender_teleport"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.1,
						"z": 0.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Witch",
			"id": "witch",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Particle",
						"event": "onmove",
						"relatedlocation": false,
						"relatedrotation": false,
						"cleartime": 3000,
						"data": "minecraft:witch_spell"
					},
					"Vector3d": {
						"x": 0.0,
						"y": 0.1,
						"z": 0.0
					}
				}
			]
		}
	}
]
```

### Example Block Trail Effects

```json
[
	{
		"EffectsData": {
			"name": "Wool",
			"id": "wool",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=brown]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=brown]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=brown]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -2.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Wool2",
			"id": "wool2",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=red]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=blue]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -4.0
					}
				}
			]
		}
	},
	{
		"EffectsData": {
			"name": "Wool3",
			"id": "wool3",
			"interval": 500,
			"ParticleDataList": [
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": 0.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -1.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -2.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=green]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -3.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": 0.0,
						"y": -1.0,
						"z": -4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": -1.0,
						"y": -1.0,
						"z": -4.0
					}
				},
				{
					"ParticlesEffect": {
						"type": "Block",
						"event": "onmove",
						"relatedlocation": true,
						"relatedrotation": true,
						"cleartime": 3000,
						"data": "minecraft:wool[color=lime]"
					},
					"Vector3d": {
						"x": 1.0,
						"y": -1.0,
						"z": -4.0
					}
				}
			]
		}
	}
]
```