Certain components provide a dropdown with a selection of preset materials, that depend on which car they're used on. Here's the materials they reference.

> [!NOTE]
> Custom Car Configs do not support this feature, you must instead select `From Path` and provide the path to the object with the material.
> This can also be used to reference any other material not available here.

> [!IMPORTANT]
> Selecting a material that is not supported by the current car will render the mesh in bright pink.

# Reference Table

### Normal Materials

| Config          | Body | Interior | Windows | Extra 1 | Extra 2 |
| --------------- | :-: | :-: | :-: | :-: | :-: |
| Freight Wagon   | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Passenger Coach | ✔️ | ❌ | ✔️ | ❌ | ❌ |
| Caboose         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DE2-480         | ✔️ | ✔️ | ✔️ | 1 | ❌ |
| DE6-860         | ✔️ | ✔️ | ✔️ | 2 | ❌ |
| DH4-670         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DM3-540         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DM1U-150        | ✔️ | 5 | ✔️ | 5 | ❌ |
| S060-440        | ✔️ | ✔️ | ✔️ | 3 | 3 |
| S282-730A       | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| S282-730B       | ✔️ | ✔️ | ❌ | 4 | 4 |
| BE2-260         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DE6-860S        | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Handcar         | ✔️ | ❌ | ❌ | ❌ | ❌ |
| Custom          | ❌ | ❌ | ❌ | ❌ | ❌ |

### Exploded Materials
If it is not available but its normal version is, you can procedurally generate from the corresponding version (except windows).

| Config          | Body| Interior | Broken Windows | Extra 1 | Extra 2 |
| --------------- | :-: | :-: | :-: | :-: | :-: |
| Freight Wagon   | ❌ | ❌ | ❌ | ❌ | ❌ |
| Passenger Coach | ❌ | ❌ | ❌ | ❌ | ❌ |
| Caboose         | ❌ | ❌ | ✔️ | ❌ | ❌ |
| DE2-480         | ✔️ | ✔️ | ✔️ | 1 | ❌ |
| DE6-860         | ✔️ | ✔️ | ✔️ | 2 | ❌ |
| DH4-670         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DM3-540         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DM1U-150        | ❌ | ❌ | ✔️ | ❌ | ❌ |
| S060-440        | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| S282-730A       | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| S282-730B       | ❌ | ❌ | ❌ | ❌ | ❌ |
| BE2-260         | ✔️ | ✔️ | ✔️ | ❌ | ❌ |
| DE6-860S        | ❌ | ❌ | ❌ | ❌ | ❌ |
| Handcar         | ❌ | ❌ | ❌ | ❌ | ❌ |
| Custom          | ❌ | ❌ | ❌ | ❌ | ❌ |

1. DE2-480 has the control deck material available and its exploded version.
2. DE6-860 has the engine material available and its exploded version.
3. S060-440 has the coal (Extra 1) and water (Extra 2) materials available.
4. S282-730B (Tender) has the coal (Extra 1) and water (Extra 2) materials available.
5. DM1U-150 (Utility Rail Vehicle) has the flatbed material available. The interior material is for the dashboard, as the rest uses a combination of multiple materials.