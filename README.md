# How big is a 300–400 kW satellite?

An interactive explainer estimating the solar arrays and radiators a high-power satellite would need. It follows [Elon Musk's post](https://x.com/i/status/2138277535976931511) about “~300kW of solar per satellite, maybe 400kW” and [Marcus House's question](https://x.com/MarcusHouse/status/2138483547094892671) about packing and deploying the arrays and radiators.

Live page: <https://infohata.github.io/sat-size/>

Open `index.html` in a browser. The page is self-contained, with no build step and no external dependencies. To publish on GitHub Pages, serve the repository's `main` branch from the root folder.

The drawing is an illustrative generic satellite, not a model of a SpaceX design. `preview.png` is a mobile screenshot.

## Calculations

- Solar area = electrical power (W) / array output (W/m²). Default output is 250 W/m², an assumed array-level estimate equal to 18.4% of sunlight at 1,361 W/m². Sunlight is assumed to strike the arrays directly; eclipses and battery charging are not modeled separately.
- Equivalent iROSA wings = solar area / 114 m², using a nominal 19 × 6 m wing. This compares area, not power.
- Waste heat = electrical power × waste-heat fraction, default 100%.
- Ideal two-sided radiator panel area = waste heat / (2 × emissivity × σ × T⁴), where σ = 5.670374419 × 10⁻⁸ W m⁻² K⁻⁴. Default temperature is 300 K and default emissivity is 0.9. Panel area counts one side; both sides emit.
- Optional environmental heating subtracts absorbed external heat per m² from the denominator. One face is assumed to see Earth with a view factor of 0.8, receiving 240 W/m² of Earth infrared and reflected sunlight equal to 29% of solar irradiance. Direct sunlight adds 1,361 W/m² if one face points at the Sun. Infrared absorption equals emissivity; solar absorptivity is separate and defaults to 0.2. If net cooling is zero or negative, the page reports that a finite radiator cannot reject the heat at that temperature.

Default result at 300 kW: 1,200 m² of solar arrays (10.5 nominal iROSA wings by area) and 363 m² of ideal radiator panels (726 m² of emitting surface). At 350 K the ideal radiator area is 196 m². With the optional edge-on environmental estimate at 300 K, it is 508 m².

## Sources

1. [Elon Musk on X, 30 December 2026](https://x.com/i/status/2138277535976931511): “~300kW of solar per satellite, maybe 400kW”.
2. [Marcus House on X, 31 December 2026](https://x.com/MarcusHouse/status/2138483547094892671): question about packing and deploying the arrays and radiators.
3. [Space.com, 3 December 2022](https://www.space.com/astronauts-spacewalk-space-station-irosa-solar-array-deployed): iROSA mass, length and motorless deployment. See also [Cité de l'espace, 6 November 2026](https://en.cite-espace.com/space-news/the-last-two-next-generation-solar-arrays-installed-on-the-iss/).
4. [NASA, 5 November 2026](https://www.nasa.gov/blogs/spacestation/2026/11/05/spacewalkers-install-final-roll-out-solar-array/): final iROSA installation and ISS power increase from 160 kW to approximately 215 kW.
5. [NASA, 9 June 2023](https://www.nasa.gov/blogs/spacestation/2023/06/09/nasa-spacewalkers-complete-solar-array-installation/): original ISS array and iROSA dimensions, and iROSA power.
6. [IAU 2015 Resolution B3, nominal solar and planetary quantities](https://arxiv.org/abs/1605.09788): nominal solar irradiance of 1,361 W/m². See also [Kopp and Lean (2011)](https://espo.nasa.gov/hs3/content/A_new_lower_value_of_total_solar_irradiance_Evidence_and_climate_significance).
7. [Spectrolab XTJ Prime data sheet](https://www.spectrolab.com/photovoltaics/XTJ-Prime_Data_Sheet.pdf): beginning-of-life and post-irradiation cell efficiency.
8. [NASA, State-of-the-Art of Small Spacecraft Technology: Thermal Control](https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/): heat transfer in vacuum, environmental heating and radiator coatings.
9. [NIST CODATA](https://physics.nist.gov/cgi-bin/cuu/Value?eqsigma): Stefan–Boltzmann constant.
10. [NASA Earth Observatory: Climate and Earth's Energy Budget](https://earthobservatory.nasa.gov/features/EnergyBalance/page2.php): absorbed sunlight and Earth's energy balance.
11. [NASA: International Space Station Facts and Figures](https://www.nasa.gov/international-space-station/space-station-facts-and-figures/): ISS dimensions.
12. [Spaceflight Now, 2 June 2021](https://spaceflightnow.com/2021/06/02/new-solar-arrays-ready-to-upgrade-international-space-stations-power-grid/): iROSA dimensions of 19 × 6 m.
13. [SpaceX Starship Users Guide, revision 1.0, March 2020](https://web.mit.edu/2.70/Reading%20Materials/SpaceX%20%20Starship_users_guide_v1.pdf) (copy hosted by MIT), page 2: fairing and payload envelope.
14. [IFAB Laws of the Game: The Field of Play](https://www.theifab.com/laws/latest/the-field-of-play/); [football pitch dimensions](https://en.wikipedia.org/wiki/Football_pitch) for the common 105 × 68 m size.
15. [Tennis court dimensions](https://en.wikipedia.org/wiki/Tennis_court), based on the International Tennis Federation rules.

## Author

Kęstutis Januškevičius, [@infohata](https://x.com/infohata).
