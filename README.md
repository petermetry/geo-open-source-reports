# Data-quality findings in public geodesy and Earth-observation data

Building my [portfolio projects](https://petermetry.github.io) on real public data turned up two concrete
problems in products the community relies on: missing antenna-metadata steps in a GNSS archive, and a
reflectance offset in a Sentinel-2 STAC catalogue that tools can apply twice. Each finding has the evidence
and a reproduction.

| # | Product | Finding | Status |
|---|---|---|---|
| 1 | Nevada Geodetic Laboratory, IGS20 `tenv3` | Antenna-metadata offsets at LICO, IPRO and ENAV missing from `steps.txt` | Not yet reported |
| 2 | Element 84 Earth Search, `sentinel-2-l2a` | `raster:bands` offset contradicts `earthsearch:boa_offset_applied` (double-offset risk) | Not yet reported |

---

## 1. Nevada Geodetic Laboratory: antenna-metadata offsets missing from `steps.txt`

**What:** In the IGS20 `tenv3` series, LICO, IPRO and ENAV (Campania, Italy) each show a large, purely
vertical offset that starts at a logged antenna change and ends months later, exactly when the antenna
height in the `tenv3` metadata column changes. Only the start is listed in `steps.txt`.

| Station | Logged equipment change | Metadata change (not in steps.txt) | Vertical offset in between |
|---|---|---|---|
| LICO | 2022-12-16 | 2023-07-11 | +246 mm, then −219 mm |
| IPRO | 2023-04-18 | 2024-09-10 | ≈ +80 mm |
| ENAV | 2023-05-03 | 2023-07-10 | +162 mm, then −139 mm |

The likely cause is that the antenna metadata was corrected some time after each swap, so the epochs in
between were processed with the old antenna values.

**Also:** `steps.txt` flags the 2026-03-09 Mw 6.0 Gulf of Naples event (USGS `us7000s39n`) as a potential
step for stations 20–40 km away. It was about 375 km deep, so the magnitude–distance rule probably
needs a depth term.

**Why it matters:** anyone fitting velocities to these stations without the second step gets a biased
vertical rate, which matters at Campi Flegrei, where the signal itself is uplift.

**Reproduce:** [campi-flegrei-gnss](https://github.com/petermetry/campi-flegrei-gnss): run `python -m cfgnss`, then see
`results/figures/fig1_offset_qa.png` and `results/stations.csv` (offsets column).

## 2. Element 84 Earth Search: `raster:bands` offset contradicts `earthsearch:boa_offset_applied`

**What:** In the `sentinel-2-l2a` collection, items with processing baseline ≥ 04.00 carry
`earthsearch:boa_offset_applied: true` (the −1000 DN offset has been removed from the COGs), but every
band's `raster:bands` still declares `scale: 0.0001, offset: -0.1`. Tools that apply `raster:bands`
automatically subtract the offset a second time: −0.1 reflectance, enough to flip MNDWI and NDVI.

```python
from pystac_client import Client
it = next(Client.open("https://earth-search.aws.element84.com/v1")
          .search(collections=["sentinel-2-l2a"], ids=["S2A_32TQQ_20230523_0_L2A"]).items())
print(it.properties["earthsearch:boa_offset_applied"])     # True
print(it.assets["nir"].extra_fields["raster:bands"])       # [{'scale': 0.0001, 'offset': -0.1, ...}]
```

**Evidence that the offset really has been removed:** over the flood scene, 1% of valid NIR pixels have
DN ≤ 2. With the declared offset that would be −0.1 reflectance. Without it, it's dark water at about 0.

**Why it matters:** confusion about this offset is already common. eoreader users have discussed whether it
should be applied to Element 84 products that already have it removed, and CDSE users report NDVI
mismatches from the same convention.

**Found in:** [emilia-romagna-flood](https://github.com/petermetry/emilia-romagna-flood), where the
Sentinel-2 scenes are read through this catalogue.
