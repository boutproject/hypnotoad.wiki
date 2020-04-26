This page is intended to collect the material for a page in the docs with advice on how to generate a non-orthogonal grid, since there are a lot of options to tweak. Anyone who manages to generate a good grid, please add advice here!

The settings
------------

| | |
| --- | --- |
| spacing at the ends of a region
| `nonorthogonal_xpoint_poloidal_spacing_length` | X-point end |
| `nonorthogonal_target_poloidal_spacing_length` | wall end |
| | |
| ranges near the X-point over which fixed poloidal position changes to orthogonal position | |
| `nonorthogonal_xpoint_poloidal_spacing_length` | range at the separatrix side of a region, also used as the default for inner and outer sides |
| `nonorthogonal_xpoint_poloidal_spacing_range_inner` | range at an inner side |
| `nonorthogonal_xpoint_poloidal_spacing_range_outer` | range at an outer side |
| | |
| ranges near the wall over which fixed poloidal position changes to orthogonal position | |
| `nonorthogonal_target_poloidal_spacing_length` | range at the separatrix side of a region, also used as the default for inner and outer sides |
| `nonorthogonal_target_poloidal_spacing_range_inner` | range at an inner side |
| `nonorthogonal_target_poloidal_spacing_range_outer` | range at an outer side |
| |  |
| `nonorthogonal_radial_range_power` | gives `p` in `(1-x**p)*range_sep + x**p*range_edge` which is the actual poloidal range used on a contour where `range_sep` is the range on the separatrix, `range_edge` is the range on an inner or outer edge and `x` is proportional to the radial index of the contour, `0` on the separatrix and `1` on the edge |
| `nonorthogonal_spacing_method` | switches between different spacing methods. The default `"combined"` is described here, the others are mainly useful for debugging as they give access to the methods that are combined in the default one |

Comments
--------
- The position of points along separatrices is the same as the 'orthogonal' position, so changes to the ranges do not affect the position of points on the separatrices, which are only affected by `*_spacing_length`
- To make a smooth grid line across the separatrix, make `nonorthogonal_range_*` for the separatrix sides of regions small so that points on contours near the separatrix are very close to the positions they would have with orthogonal spacing
- Orthogonal spacing would make the points at the inner or outer edges very close together (near X-points) or displaced from the wall (near targets), so the `nonorthogonal_range_*` for the inner or outer edges probably needs to be larger.
- `nonorthogonal_range_radial_power` gives some control over the radial position of the transition in the (poloidal) ranges, use values in the range [0, 1) to make more contours close to inner or outer side spacing, or values >1 to make more contours close to the separatrix spacing