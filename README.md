# Open-source and open-data contributions: ready to file

Building my [portfolio projects](https://petermetry.github.io) against real public data turned up four concrete problems in tools and datasets
the community relies on. Each item below has the evidence, a reproduction and a draft text. Reporting
them well is a visible open-source contribution and good interview material ("I found and reported a
metadata error in a public GNSS archive").

**Before filing anything:** search the project's existing issues and discussions, because someone may have
reported it already. Edit the drafts into your own words, and file them from your own account.

---

## 1. Nevada Geodetic Laboratory: antenna-metadata offsets missing from `steps.txt` (email)

**What:** In the IGS20 `tenv3` series, LICO, IPRO and ENAV (Campania, Italy) each show a large, purely
vertical offset that starts at a logged antenna change and ends months later, exactly when the antenna
height in the `tenv3` metadata column changes. Only the start is listed in `steps.txt`.

| Station | Logged equipment change | Metadata change (not in steps.txt) | Vertical offset in between |
|---|---|---|---|
| LICO | 2022-12-16 | 2023-07-11 | +246 mm, then −219 mm |
| IPRO | 2023-04-18 | 2024-09-10 | ≈ +80 mm |
| ENAV | 2023-05-03 | 2023-07-10 | +162 mm, then −139 mm |

**Also:** `steps.txt` flags the 2026-03-09 Mw 6.0 Gulf of Naples event (USGS `us7000s39n`) as a potential
step for stations 20–40 km away. It was about 375 km deep, so the magnitude–distance rule probably
needs a depth term.

**Reproduce:** [campi-flegrei-gnss](https://github.com/petermetry/campi-flegrei-gnss): run `python -m cfgnss`, then see
`results/figures/fig1_offset_qa.png` and `results/stations.csv` (offsets column).

**Draft email** (to the NGL contact on geodesy.unr.edu):

> Subject: Possible antenna-metadata offsets at LICO / IPRO / ENAV (IGS20 tenv3)
>
> Dear NGL team, thank you for the open GNSS products, which I use for a Campi Flegrei deformation study.
> At LICO, IPRO and ENAV the IGS20 tenv3 vertical shows a large offset that begins at the antenna change
> listed in steps.txt and ends when the antenna-height column changes (LICO: +246 mm on 2022-12-16,
> −219 mm on 2023-07-11; ENAV: +162 mm on 2023-05-03, −139 mm on 2023-07-10; IPRO: ≈ +80 mm until
> 2024-09-10). The second dates are not in steps.txt. It looks like the antenna metadata was corrected
> after the swap, and earlier epochs may have been processed with the old values. Separately, steps.txt
> lists the 2026-03-09 M6.0 (us7000s39n, ~375 km deep) as a candidate step for stations 20–40 km away.
> Plots and code: https://github.com/petermetry/campi-flegrei-gnss. Kind regards, Peter Metry

## 2. Element 84 Earth Search: `raster:bands` offset contradicts `earthsearch:boa_offset_applied` (GitHub issue)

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

Evidence that the offset really has been removed: over the flood scene, 1% of valid NIR pixels have DN ≤ 2.
With the declared offset that would be −0.1 reflectance. Without it, it's dark water at about 0.

Confusion about this offset is already common. eoreader users discussed whether
it should be applied to Element 84 products that already have it removed, and CDSE users report NDVI
mismatches from the same convention. So first search `element84/earth-search` for an
existing issue, and add this reproducible case there if one exists.

**Draft issue title:** *sentinel-2-l2a: raster:bands offset −0.1 present on items with
earthsearch:boa_offset_applied=true (double-offset risk)*

## 3. Station operators: monument and metadata notes (email, optional)

The same LICO/ENAV/IPRO findings are worth a short, polite note to the network operators, with the same
plots. Find the contacts on the station pages linked from NGL.

## 4. A code contribution path

To build a GitHub contribution history, aim for one merged PR in a library you used here:

* **pystac-client / odc-stac / stackstac:** a docs example, or a check that warns when `raster:bands`
  offsets conflict with provider flags, building on item 2.
* **pyproj / rasterio:** look for issues labelled `good first issue` or `documentation`. Documentation PRs
  get merged fastest and still show up on your profile.
* **georinex:** add a test fixture with a mid-file RINEX 2 event record (flag 4), the case that broke the
  first version of the parser in project 04, if it isn't covered yet.

Workflow: fork, branch, add a failing test, fix, run the project's linters/tests, then open a PR that links
the issue. Keep PRs small: one behaviour per PR.
