# HVAC Map Planning Reference

Use this as the compact design reference. The full measured catalog is `HVAC_piece_catalog.csv`.

Most named pieces use 25.4 mm per grid square on their long footprint dimension. Many tunnel pieces are wider than their named grid footprint because they include walls/clips/detail outside the playable corridor footprint.

## Straight tunnel runs
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC I 1x1 A-G v* | 1x1 | 7 | A, B, C, D, E, F, G | 25.4 x 58.77 x 38.63 mm | `HVAC_Tunnels_011\Tunnels I\1x1\HVAC I 1x1 A v01.STL` |
| HVAC I 1x2 A-G v* | 1x2 | 8 | A, B, C, D, E, F, G | 50.8 x 62.2 x 39.77-39.78 mm | `HVAC_Tunnels_011\Tunnels I\1x2\HVAC I 1x2 A v01.STL` |
| HVAC I 1x3 A-G v* | 1x3 | 8 | A, B, C, D, E, F, G | 76.2 x 62.2 x 39.78 mm | `HVAC_Tunnels_011\Tunnels I\1x2\HVAC I 1x3 C02 v02.STL` |
| HVAC I 1x4 A-G v* | 1x4 | 7 | A, B, C, D, E, F, G | 101.6 x 62.23-69.83 x 39.78 mm | `HVAC_Tunnels_011\Tunnels I\1x4\HVAC I 1x4 A v01.STL` |
| HVAC I 1x5 A-G v* | 1x5 | 7 | A, B, C, D, E, F, G | 127 x 69.83 x 39.78 mm | `HVAC_Tunnels_011\Tunnels I\1x5\HVAC I 1x5 A v01.STL` |

## L turns
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC L 2x2 A-G v* | 2x2 | 7 | A, B, C, D, E, F, G | 69.2 x 69.2 x 39.78 mm | `HVAC_Tunnels_011\Tunnels L\HVAC L 2x2 A v01.STL` |

## T junctions
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC T 3x2 A-G v* | 3x2 | 7 | A, B, C, D, E, F, G | 69.2 x 76.2 x 39.78 mm | `HVAC_Tunnels_011\Tunnels T\HVAC T 3x2 A v01.STL` |

## X junctions
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC X 3x3 A-G v* | 3x3 | 7 | A, B, C, D, E, F, G | 76.2 x 76.2 x 39.78 mm | `HVAC_Tunnels_011\Tunnels X\3x3\HVAC X 3x3 A v01.STL` |
| HVAC X Offset 4x4 A-G v* | 4x4 | 7 | A, B, C, D, E, F, G | 101.72 x 101.72 x 39.78 mm | `HVAC_Tunnels_011\Tunnels X\4x4 Offset\HVAC X Offset 4x4 A v01.STL` |

## Rooms
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC D 3x4 A-G | 3x4 | 2 | A, G | 120.5-127 x 122.18-127 x 54.91-57.85 mm | `HVAC_Tunnels_011\Rooms D\HVAC D 3x4 A.STL` |
| HVAC D 3x4 H v* | 3x4 | 1 | - | 120.5 x 122.18 x 54.91 mm | `HVAC_Floor_Style_H_001\Rooms\HVAC D 3x4 H v01.STL` |
| HVAC I 3x5 A-G v* | 3x5 | 2 | A, G | 127 x 127 x 42.33-51.52 mm | `HVAC_Tunnels_011\Rooms I\HVAC I 3x5 A v01.STL` |
| HVAC I 3x5 H v* | 3x5 | 1 | - | 127 x 127 x 42.33 mm | `HVAC_Floor_Style_H_001\Rooms\HVAC I 3x5 H v01.STL` |
| HVAC L 4x4 A-G v* | 4x4 | 3 | A, B, G | 127 x 127 x 42.33-45.97 mm | `HVAC_Tunnels_011\Rooms L\HVAC L 4x4 A v01.STL` |
| HVAC L 4x4 H v* | 4x4 | 1 | - | 127 x 127 x 42.33 mm | `HVAC_Floor_Style_H_001\Rooms\HVAC L 4x4 H v01.STL` |
| HVAC D 5x3 A-G | 5x3 | 1 | G | 113.81 x 145.6 x 39.78 mm | `HVAC_Tunnels_011\Rooms D\HVAC D 5x3 G.STL` |
| HVAC D 5x3 A-G v* | 5x3 | 1 | A | 128.62 x 147.6 x 79.79 mm | `HVAC_Tunnels_011\Rooms D\HVAC D 5x3 A v02.STL` |
| HVAC D 5x3 H v* | 5x3 | 1 | - | 113.81 x 145.6 x 39.78 mm | `HVAC_Floor_Style_H_001\Rooms\HVAC D 5x3 H v01.STL` |
| HVAC D 5x3 Hatch | 5x3 | 1 | - | 22.49 x 22.49 x 6.5 mm | `HVAC_Tunnels_011\Rooms D\HVAC D 5x3 Hatch.STL` |
| HVAC T 5x4 A-G v* | 5x4 | 2 | A, G | 127 x 127 x 45.41 mm | `HVAC_Tunnels_011\Rooms T\HVAC T 5x4 A v01.STL` |
| HVAC T 5x4 H v* | 5x4 | 1 | - | 127 x 127 x 45.41 mm | `HVAC_Floor_Style_H_001\Rooms\HVAC T 5x4 H v01.STL` |
| HVAC X 5x5 A-G v* | 5x5 | 2 | A, G | 127 x 127 x 39.78 mm | `HVAC_Tunnels_011\Rooms X\HVAC X 5x5 A v01.STL` |
| HVAC X 5x5 H v* | 5x5 | 1 | - | 127 x 127 x 39.77 mm | `HVAC_Floor_Style_H_001\Rooms\HVAC X 5x5 H v01.STL` |

## Floor Style H alternates
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC C-Kit Corner H v* | - | 1 | - | 43.85 x 43.8 x 39.78 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Corner H v01.STL` |
| HVAC C-Kit Straight 1x1 H v* | 1x1 | 1 | - | 25.4 x 43.82 x 39.78 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Straight 1x1 H v01.STL` |
| HVAC C-Kit Tile 1x1 H v* | 1x1 | 1 | - | 25.4 x 25.4 x 17.11 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Tile 1x1 H v01.STL` |
| HVAC D 1x1 H v* | 1x1 | 1 | - | 62.2 x 42.31 x 39.93 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC D 1x1 H v01.STL` |
| HVAC I 1x1 H v* | 1x1 | 1 | - | 25.4 x 58.77 x 38.63 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC I 1x1 H v01.STL` |
| HVAC C-Kit Straight 1x2 H v* | 1x2 | 1 | - | 50.8 x 43.8 x 39.78 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Straight 1x2 H v01.STL` |
| HVAC C-Kit Tile 1x2 H v* | 1x2 | 1 | - | 50.8 x 25.4 x 17.11 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Tile 1x2 H v01.STL` |
| HVAC I 1x2 H v* | 1x2 | 1 | - | 50.8 x 62.2 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC I 1x2 H v01.STL` |
| HVAC C-Kit Straight 1x3 H v* | 1x3 | 1 | - | 76.2 x 43.8 x 39.78 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Straight 1x3 H v01.STL` |
| HVAC I 1x3 H v* | 1x3 | 1 | - | 76.2 x 62.2 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC I 1x3 H v01.STL` |
| HVAC C-Kit Straight 1x4 H v* | 1x4 | 1 | - | 101.6 x 43.82 x 39.78 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Straight 1x4 H v01.STL` |
| HVAC I 1x4 H v* | 1x4 | 1 | - | 101.6 x 66.03 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC I 1x4 H v01.STL` |
| HVAC C-Kit Straight 1x5 H v* | 1x5 | 1 | - | 127 x 47.62 x 39.78 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Straight 1x5 H v01.STL` |
| HVAC I 1x5 H v* | 1x5 | 1 | - | 127 x 69.83 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC I 1x5 H v01.STL` |
| HVAC C-Kit Tile 2x2 H v* | 2x2 | 1 | - | 50.8 x 50.8 x 17.11 mm | `HVAC_Floor_Style_H_001\C-Kit H\HVAC C-Kit Tile 2x2 H v01.STL` |
| HVAC L 2x2 H v* | 2x2 | 1 | - | 69.2 x 69.2 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC L 2x2 H v01.STL` |
| HVAC T 3x2 H v* | 3x2 | 1 | - | 69.2 x 76.2 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC T 3x2 H v01.STL` |
| HVAC X 3x3 H v* | 3x3 | 1 | - | 76.2 x 76.2 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC X 3x3 H v01.STL` |
| HVAC X Offset 4x4 H v* | 4x4 | 1 | - | 101.6 x 101.6 x 39.78 mm | `HVAC_Floor_Style_H_001\Corridors\HVAC X Offset 4x4 H v01.STL` |

## Service tunnels
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC ST Entrance Grate v* | - | 1 | - | 28.42 x 22.94 x 3.94 mm | `HVAC_Service_Tunnels_001\HVAC ST Entrance Grate v01.STL` |
| HVAC ST Entrance v* | - | 1 | - | 38.47 x 36.07 x 25.38 mm | `HVAC_Service_Tunnels_001\HVAC ST Entrance v01.STL` |
| HVAC ST I 1x Column B v* | - | 1 | B | 38.48 x 48.66 x 25.4 mm | `HVAC_Service_Tunnels_001\HVAC ST I 1x Column B v01.STL` |
| HVAC ST I 1x Column v* | - | 1 | - | 38.48 x 48.66 x 25.4 mm | `HVAC_Service_Tunnels_001\HVAC ST I 1x Column v01.STL` |
| HVAC ST I 1x v* | - | 1 | - | 38.47 x 12.73 x 25.4 mm | `HVAC_Service_Tunnels_001\HVAC ST I 1x v01.STL` |
| HVAC ST Junction L v* | - | 1 | - | 31.94 x 12.73 x 31.94 mm | `HVAC_Service_Tunnels_001\HVAC ST Junction L v01.STL` |
| HVAC ST Junction T v* | - | 1 | - | 31.94 x 12.73 x 25.4 mm | `HVAC_Service_Tunnels_001\HVAC ST Junction T v01.STL` |
| HVAC ST Junction X v* | - | 1 | - | 25.4 x 9.87 x 25.4 mm | `HVAC_Service_Tunnels_001\HVAC ST Junction X v01.STL` |
| HVAC ST Ladder v* | - | 1 | - | 38.47 x 48.66 x 29.7 mm | `HVAC_Service_Tunnels_001\HVAC ST Ladder v01.STL` |
| HVAC ST Riser v* | - | 1 | - | 31.75 x 15.89 x 25.4 mm | `HVAC_Service_Tunnels_001\HVAC ST Riser v01.STL` |

## C-Kit pieces
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC C-Kit Corner Low v* | - | 1 | - | 43.85 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Corner Low v01.STL` |
| HVAC C-Kit Corner Reverse v* | - | 1 | - | 25.4 x 25.4 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Corner Reverse v01.STL` |
| HVAC C-Kit Corner v* | - | 1 | - | 43.85 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Corner v01.STL` |
| HVAC C-Kit J Left v* | - | 1 | - | 43.8 x 18.42 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit J Left v01.STL` |
| HVAC C-Kit J Right v* | - | 1 | - | 43.8 x 18.42 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit J Right v01.STL` |
| HVAC C-Kit S Left v* | - | 1 | - | 25.4 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit S Left v01.STL` |
| HVAC C-Kit S Right v* | - | 1 | - | 25.4 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit S Right v01.STL` |
| HVAC C-Kit Straight Fill v* | - | 1 | - | 25.4 x 18.42 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight Fill v01.STL` |
| HVAC C-Kit Straight 1x1 v* | 1x1 | 1 | - | 25.4 x 43.82 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight 1x1 v01.STL` |
| HVAC C-Kit Straight Low 1x1 v* | 1x1 | 1 | - | 25.4 x 43.82 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight Low 1x1 v01.STL` |
| HVAC C-Kit Tile 1x1 v* | 1x1 | 1 | - | 25.4 x 25.4 x 17.48 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile 1x1 v01.STL` |
| HVAC C-Kit Tile Entrance 1x1 v* | 1x1 | 1 | - | 25.4 x 25.4 x 17.5 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile Entrance 1x1 v01.STL` |
| HVAC C-Kit Tile Low 1x1 v* | 1x1 | 1 | - | 25.4 x 25.4 x 11.85 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile Low 1x1 v01.STL` |
| HVAC C-Kit Straight 1x2 v* | 1x2 | 1 | - | 50.8 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight 1x2 v01.STL` |
| HVAC C-Kit Straight Low 1x2 v* | 1x2 | 1 | - | 50.8 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight Low 1x2 v01.STL` |
| HVAC C-Kit Straight 1x3 v* | 1x3 | 1 | - | 76.2 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight 1x3 v01.STL` |
| HVAC C-Kit Straight Low 1x3 v* | 1x3 | 1 | - | 76.2 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight Low 1x3 v01.STL` |
| HVAC C-Kit Straight 1x4 v* | 1x4 | 1 | - | 101.6 x 43.82 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight 1x4 v01.STL` |
| HVAC C-Kit Straight Low 1x4 v* | 1x4 | 1 | - | 101.6 x 43.8 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight Low 1x4 v01.STL` |
| HVAC C-Kit Straight 1x5 v* | 1x5 | 1 | - | 130.05 x 47.62 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight 1x5 v02.STL` |
| HVAC C-Kit Straight Low 1x5 v* | 1x5 | 1 | - | 130.05 x 47.62 x 39.78 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Straight Low 1x5 v02.STL` |
| HVAC C-Kit Tile 2x1 v* | 2x1 | 1 | - | 50.8 x 25.4 x 17.48 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile 2x1 v01.STL` |
| HVAC C-Kit Tile Low 2x1 v* | 2x1 | 1 | - | 50.8 x 25.4 x 11.85 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile Low 2x1 v01.STL` |
| HVAC C-Kit Tile 2x2 v* | 2x2 | 1 | - | 50.8 x 50.8 x 17.48 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile 2x2 v01.STL` |
| HVAC C-Kit Tile Low 2x2 v* | 2x2 | 1 | - | 50.8 x 50.8 x 11.85 mm | `HVAC_Tunnels_011\C-Kit\HVAC C-Kit Tile Low 2x2 v01.STL` |

## Utility doors, risers, terminus pieces
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC Chute A v* | - | 1 | A | 62.2 x 81.55 x 39.95 mm | `HVAC_Tunnels_011\Utility\HVAC Chute A v01.STL` |
| HVAC Door 2.0 A v* | - | 1 | A | 3.87 x 50.47 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 A v01.STL` |
| HVAC Door 2.0 B v* | - | 1 | B | 3.87 x 50.47 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 B v01.STL` |
| HVAC Door 2.0 C v* | - | 1 | C | 3.87 x 50.47 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 C v01.STL` |
| HVAC Door 2.0 D v* | - | 1 | D | 3.87 x 50.48 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 D v01.STL` |
| HVAC Door 2.0 E v* | - | 1 | E | 3.87 x 50.47 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 E v01.STL` |
| HVAC Door 2.0 F v* | - | 1 | F | 3.87 x 50.48 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 F v01.STL` |
| HVAC Door 2.0 G v* | - | 1 | G | 4.46 x 50.47 x 47.17 mm | `HVAC_Tunnels_011\Utility\HVAC Door 2.0 G v01.STL` |
| HVAC Door A v* | - | 1 | A | 3.87 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door A v01.STL` |
| HVAC Door B v* | - | 1 | B | 3.87 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door B v01.STL` |
| HVAC Door Back 2.0 v* | - | 1 | - | 49.53 x 64.91 x 13.96 mm | `HVAC_Tunnels_011\Utility\HVAC Door Back 2.0 v01.STL` |
| HVAC Door Back Universal | - | 1 | - | 49.53 x 64.91 x 9.01 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door Back Universal.STL` |
| HVAC Door Back v* | - | 1 | - | 49.53 x 64.91 x 9.01 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door Back v02.STL` |
| HVAC Door C v* | - | 1 | C | 3.87 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door C v01.STL` |
| HVAC Door D v* | - | 1 | D | 3.87 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door D v01.STL` |
| HVAC Door E v* | - | 1 | E | 3.87 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door E v01.STL` |
| HVAC Door F v* | - | 1 | F | 3.87 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door F v01.STL` |
| HVAC Door Front 2.0 v* | - | 1 | - | 49.53 x 64.91 x 12.05 mm | `HVAC_Tunnels_011\Utility\HVAC Door Front 2.0 v01.STL` |
| HVAC Door Front GTiles v* | - | 1 | - | 54.98 x 64.91 x 10.25 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door Front GTiles v03.STL` |
| HVAC Door Front Universal | - | 1 | - | 49.53 x 64.91 x 10.25 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door Front Universal.STL` |
| HVAC Door Front v* | - | 1 | - | 54.98 x 64.91 x 10.25 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door Front v03.STL` |
| HVAC Door G v* | - | 1 | G | 4.46 x 50.48 x 45.67 mm | `HVAC_Tunnels_011\Utility\Legacy Files\HVAC Door G v01.STL` |
| HVAC Door Iris v* | - | 1 | - | 50.48 x 45.82 x 3.86 mm | `HVAC_Tunnels_011\Utility\HVAC Door Iris v01.STL` |
| HVAC Door Tile Frame v* | - | 1 | - | 25.89 x 79.37 x 69.52 mm | `HVAC_Tunnels_011\Utility\HVAC Door Tile Frame v02.STL` |
| HVAC Door Tile Grate v* | - | 1 | - | 51.19 x 31.4 x 7.41 mm | `HVAC_Tunnels_011\Utility\HVAC Door Tile Grate v01.STL` |
| HVAC Door Tile Iris v* | - | 1 | - | 25.69 x 71.48 x 67.03 mm | `HVAC_Tunnels_011\Utility\HVAC Door Tile Iris v02.STL` |
| HVAC Riser Arch v* | - | 1 | - | 62.8 x 42.4 x 69.89 mm | `HVAC_Tunnels_011\Utility\HVAC Riser Arch v01.STL` |
| HVAC Riser v* | - | 1 | - | 10.8 x 42.4 x 69.89 mm | `HVAC_Tunnels_011\Utility\HVAC Riser v01.STL` |
| HVAC Terminus Door | - | 1 | - | 6.19 x 47.85 x 36.47 mm | `HVAC_Tunnels_011\Utility\HVAC Terminus Door.STL` |
| HVAC Terminus Frame | - | 1 | - | 12.7 x 62.2 x 39.78 mm | `HVAC_Tunnels_011\Utility\HVAC Terminus Frame.STL` |
| HVAC Tunnel Terminus v* | - | 1 | - | 12.7 x 62.2 x 42.33 mm | `HVAC_Tunnels_011\Utility\HVAC Tunnel Terminus v01.STL` |
| HVAC D 1x1 A-G v* | 1x1 | 3 | A, E, G | 62.2 x 42.31 x 39.93 mm | `HVAC_Tunnels_011\Utility\HVAC D 1x1 A v01.STL` |
| HVAC I 1x1 Hole v* | 1x1 | 1 | - | 25.51 x 58.77 x 38.63 mm | `HVAC_Tunnels_011\Utility\HVAC I 1x1 Hole v01.STL` |

## Transition couplings
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC Coupling OO Base v* | - | 1 | - | 50.8 x 101.6 x 68.3 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO Base v01.STL` |
| HVAC Coupling OO Fan Looser v* | - | 1 | - | 41.84 x 42.41 x 9.9 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO Fan Looser v01.STL` |
| HVAC Coupling OO Fan v* | - | 1 | - | 41.84 x 42.41 x 9.9 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO Fan v01.STL` |
| HVAC Coupling OO OxyPump v* | - | 1 | - | 76.2 x 127 x 91.07 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO OxyPump v02.STL` |
| HVAC Coupling OO Tealight v* | - | 1 | - | 31.68 x 79.02 x 60 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO Tealight v01.STL` |
| HVAC Coupling OO Top v* | - | 1 | - | 41.6 x 101.6 x 23.24 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO Top v01.STL` |
| HVAC Coupling OO Vent v* | - | 1 | - | 47.31 x 52.18 x 7.84 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling OO Vent v02.STL` |
| HVAC Coupling SF Fan Looser v* | - | 1 | - | 49.51 x 50.19 x 11.72 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling SF Fan Looser v01.STL` |
| HVAC Coupling SF Fan v* | - | 1 | - | 49.51 x 50.19 x 11.72 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling SF Fan v01.STL` |
| HVAC Coupling SF Vent v* | - | 1 | - | 56.68 x 61.76 x 9.29 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling SF Vent v01.STL` |
| HVAC Coupling SF Wall v* | - | 1 | - | 44.99 x 101.6 x 69.85 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling SF Wall v01.STL` |
| HVAC Coupling SF v* | - | 1 | - | 16.73 x 94.32 x 68.5 mm | `HVAC_Tunnels_011\Transitional\HVAC Coupling SF v01.STL` |

## Clips
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| DRMCv2 Clip | - | 1 | - | 11.1 x 15.61 x 5.1 mm | `Clip_System_v02\DRMCv2 Clip.STL` |
| DRMCv2 Clip Half | - | 1 | - | 11.1 x 7.81 x 5.1 mm | `Clip_System_v02\DRMCv2 Clip Half.STL` |
| DRMCv2 Clip Half Hole | - | 1 | - | 11.1 x 7.81 x 5.1 mm | `Clip_System_v02\DRMCv2 Clip Half Hole.STL` |
| DRMCv2 Clip Standard to Slim | - | 1 | - | 11.1 x 15.61 x 5.1 mm | `Clip_System_v02\DRMCv2 Clip Standard to Slim.STL` |
| DRMCv2 Slim Clip | - | 1 | - | 11.1 x 15.61 x 2 mm | `Clip_System_v02\DRMCv2 Slim Clip.STL` |
| DRMCv2 Slim Clip Half | - | 1 | - | 11.1 x 7.81 x 2 mm | `Clip_System_v02\DRMCv2 Slim Clip Half.STL` |

## Other
| Piece family | Intended footprint | Variants/files | Variant letters | Measured bbox | Example file |
|---|---:|---:|---|---:|---|
| HVAC Control Room | - | 1 | - | 182.65 x 198.72 x 54.97 mm | `HVAC_Tunnels_011\Control Room\HVAC Control Room.STL` |
| HVAC Control Room Split A | - | 1 | A | 97.29 x 106.54 x 54.97 mm | `HVAC_Tunnels_011\Control Room\HVAC Control Room Split A.STL` |
| HVAC Control Room Split B | - | 1 | B | 90.93 x 103.85 x 49.47 mm | `HVAC_Tunnels_011\Control Room\HVAC Control Room Split B.STL` |
| HVAC Control Room Split C | - | 1 | C | 161.84 x 96.96 x 38.62 mm | `HVAC_Tunnels_011\Control Room\HVAC Control Room Split C.STL` |
| SF Ladder v* | - | 1 | - | 23.4 x 62.75 x 16.63 mm | `SF_Ladder_v01\SF Ladder v01.STL` |
