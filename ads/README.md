# Advertising spots in J-Town Playground

Every spot has a fixed number. An empty spot shows "Pasang iklan di sini" and its number. To put a brand up, nothing has to be built again:

1. Save the picture as JPG or PNG in this folder, for example `brand-a.jpg`. Best size: see the table. Keep each file under 400 KB.
2. Open `ads.json` and write the number of the spot with the name of the picture:

```json
{
  "spots": {
    "LED-05": { "pictures": ["brand-a.jpg", "brand-a-2.jpg"], "seconds": 6 },
    "WAL-01": { "pictures": ["brand-b.jpg"] }
  }
}
```

3. Save. Players see it the next time they open the game, within an hour at the latest. To take a brand down, remove its line.

LED screens can show up to five pictures, one after the other. Printed boards show the first one.
The game counts how many seconds each spot was in view, per day and without names. Only the owner can read these numbers.

House rules: no advertising on or near the mosque, and no brand is ever tied to a villain or a gang.

| Number | Kind | Place | Size in the city | Picture size (pixels) |
|---|---|---|---|---|
| LED-01 | LED screen | Tower screen over Jalan Kemuning, south | 10.8 x 6.9 m | 1024 x 654 |
| LED-02 | LED screen | Tower screen over Jalan Kemuning, north, above the weapon shop | 10.8 x 6.9 m | 1024 x 654 |
| LED-03 | LED screen | Giant screen at the gate of Cakra CBD | 16.0 x 5.6 m | 1024 x 358 |
| LED-04 | LED screen | Wall screen above Otot Kawat Mega Gym | 9.0 x 4.5 m | 1024 x 512 |
| LED-05 | LED screen | Wall screen above Kopi Gultik, where every game begins | 9.0 x 4.5 m | 1024 x 512 |
| BIL-01 | Billboard | Billboard at the north end of Jalan Kemuning | 8.1 x 4.1 m | 1024 x 518 |
| BIL-02 | Billboard | Billboard at the crossing by the night market road | 8.1 x 4.1 m | 1024 x 518 |
| BIL-03 | Billboard | Billboard at the north-west crossing | 8.1 x 4.1 m | 1024 x 518 |
| WAL-01 | Wall banner | Side wall of the tower next to Bank Celengan | 9.0 x 4.5 m | 1024 x 512 |
| WAL-02 | Wall banner | Side wall of Sultan Roda | 9.0 x 4.5 m | 1024 x 512 |
| WAL-03 | Wall banner | Side wall of Kopi Gultik | 9.0 x 4.5 m | 1024 x 512 |
| WAL-04 | Wall banner | House wall in the western kampung | 5.4 x 2.7 m | 1024 x 512 |
| TOT-01 | LED totem, both sides | Pavement in front of Kopi Gultik | 1.5 x 2.7 m | 553 x 1024 |
| TOT-02 | LED totem, both sides | Pavement by Hotel Seribu Lampu | 1.5 x 2.7 m | 553 x 1024 |
| TOT-03 | LED totem, both sides | Pavement by Sasana Tarung Senja | 1.5 x 2.7 m | 553 x 1024 |
| TOT-04 | LED totem, both sides | Pavement by Otot Kawat Mega Gym | 1.5 x 2.7 m | 553 x 1024 |
| TOT-05 | LED totem, both sides | Pavement by Sultan Roda | 1.5 x 2.7 m | 553 x 1024 |
| TOT-06 | LED totem, both sides | Cakra CBD, west pavement | 1.5 x 2.7 m | 553 x 1024 |
| TOT-07 | LED totem, both sides | Cakra CBD, main street | 1.5 x 2.7 m | 553 x 1024 |
| STA-01 | Free-standing board, both sides | Gate of Cakra CBD | 6.0 x 3.0 m | 1024 x 515 |
| STA-02 | Free-standing board, both sides | Cakra CBD, main street, north side | 6.0 x 3.0 m | 1024 x 515 |
| STA-03 | Free-standing board, both sides | Cakra CBD, east side | 6.0 x 3.0 m | 1024 x 515 |
