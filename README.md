# CelestialSphereDynamicsUnity

This project corresponds to the implementation stage of the sky simulator as part of the Virtual Observatory project for the virtualization of the [CCA/UFSCar Open-Air Observatory](http://observe.ufscar.br/atividades/observatorio/observatorio.html).  

The Virtual Observatory project is a collaboration between UFSCar (Araras campus), Unicamp (Limeira campus), and Universidad Nacional de Ingeniería (Peru). It is part of the project "Astronomia e Cultura Astronômica: do céu real ao céu virtual" (Astronomy and Astronomical Culture: from the real sky to the virtual sky), funded by CNPq through Call CNPq/MCTI/FNDCT 39/2022 “Support Program for Museums and Science and Technology Centers and Scientific-Cultural Spaces” (process 407086/2022-6) within Line 3: Scientific Communication and Museum Education.

This software was developed between August and September 2023 by the Brazilian team. The Peruvian team was responsible for the implementation of the virtualization and navigation through the [Open-Air Observatory](https://observe.ufscar.br/atividades/observatorio/observatorio.html) plaza (not contained in this repository).

We have recorded a [playlist](https://youtube.com/playlist?list=PLCH_SccpjT1yLj5erYdEkFS7n1oH9H0Vm&si=iZUlEc4R6u1q3jIl) with detailed explanations regarding the implemented code and the celestial motion equations used, which were based on the work of Paul Schlyter available at https://stjarnhimlen.se/comp/ppcomp.html.

## Project Structure

The project is organized into the following key components within the `Assets` directory:

### Scripts
- `celestialSphere.cs`: The core logic of the simulator. It handles the positioning of celestial bodies (planets, moon, sun) based on time and geographic coordinates using astronomical algorithms.
- `starField.cs`: Responsible for rendering the background stars using data from astronomical catalogs, handling magnitude-based visibility and color.
- `constellationLines.cs`: Draws the lines connecting stars to visualize constellations.
- `equatorialGrid.cs`: Generates and displays the coordinate grid for the celestial sphere (Right Ascension and Declination).
- `cameraMovement.cs`: Implements user controls for navigating the virtual environment.

### Data
- `bsc5.dat`: Yale Bright Star Catalog, used for star positions and magnitudes.
- `SnT_constellations.dat`: Data file containing the definitions of constellation figures.
- `constellation_boundaries.dat`: Official IAU constellation boundary coordinates.
- `IAU-CSN.dat`: International Astronomical Union official star names.
- `constellation_names.eng.dat`: English names for constellations.

### Materials
- Material assets (`.mat`) provide visual textures for the ground, planets (Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune), and the Moon.

## Requirements
- Unity 2022.3 or later.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
