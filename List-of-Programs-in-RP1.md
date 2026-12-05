Solid: Must be completed
Dashed: Must be active
 
```mermaid
flowchart LR
    EarlyXPlanes["X-Plane Research"]
    SuborbRocketDev["Early Rocket Development"]
    SuborbRocketResearch["Suborbital Research"]
    EarlySatellites["Early Satellites (Light)"]
    EarlySatellites_Heavy["Early Satellites (Heavy)"]
    EarthObservationScience1["Early Earth Observation Satellites"]
    EarthObservationScience2["Operational Earth Observation"]
    EarthObservationScience3["Advanced Earth Observation"]
    SkoposCommercialApplications0["Early Commercial Applications"]
    SkoposCommercialApplications1["First Generation Commercial Applications"]
    SkoposCommercialApplications2["Second Generation Commercial Applications"]
    SkoposCommercialApplications3["Third Generation Commercial Applications"]
    EarlyLunarProbes["Early Lunar Probes"]
    UncrewedLunarSurface["Uncrewed Lunar Surface Exploration"]
    CrewedOrbitEarly["Crewed Orbit"]
    CrewedOrbitAdv["Advanced Crewed Orbit"]
    EarlySpacePlanes["Early Space Planes"]
    EarlyInnerPlanetProbes["Early Inner Planet Probes"]
    CrewedLunar["Crewed Lunar Exploration"]
    EarlyEarthSpaceStation["Early Earth Space Stations"]
    MarsSurfaceExp["Mars Surface Exploration"]
    VenusSurfaceExp["Venus Surface Exploration"]
    SmallBodiesFlyby["Small Bodies Flyby"]
    MercuryExploration["Mercury Exploration"]
    AsteroidExploration["Asteroid Exploration"]
    JupiterObservation["Jupiter Observation"]
    SaturnObservation["Saturn Observation"]
    OuterPlanetFlyby["Outer Planet Flyby"]
    OuterGasGiantSurvey["Outer Gas Giant Survey"]
    PlutoLandings["Plutonian Landings"]
    EarlyLunarHabitation["Early Lunar Habitation"]
    CrewedMarsExp["Crewed Mars Exploration"]
    any1((ANY)) --> EarlySatellites
    SuborbRocketDev --> any1
    SuborbRocketResearch --> any1
    any2((ANY)) --> EarlySatellites_Heavy
    SuborbRocketDev --> any2
    SuborbRocketResearch --> any2
    any3((ANY)) --> EarthObservationScience1
    EarlySatellites --> any3
    EarlySatellites_Heavy --> any3
    EarthObservationScience1 --> EarthObservationScience2
    EarthObservationScience2 --> EarthObservationScience3
    any4((ANY)) --> SkoposCommercialApplications0
    EarlySatellites --> any4
    EarlySatellites_Heavy --> any4
    f_Tracking_Station_Level_3(["Tracking Station Level 3"]) --> SkoposCommercialApplications0
    SkoposCommercialApplications0 --> SkoposCommercialApplications1
    SkoposCommercialApplications1 --> SkoposCommercialApplications2
    SkoposCommercialApplications2 --> SkoposCommercialApplications3
    any5((ANY)) --> EarlyLunarProbes
    c_FirstScienceSat(["Contract: First Scientific Satellite"]) --> any5
    c_FirstScienceSat_Heavy(["Contract: First Scientific Satellite (1000 kg)"]) --> any5
    EarlyLunarProbes --> UncrewedLunarSurface
    any6((ANY)) --> CrewedOrbitEarly
    EarlySatellites --> any6
    EarlySatellites_Heavy --> any6
    CrewedOrbitEarly --> CrewedOrbitAdv
    any7((ANY)) --> EarlySpacePlanes
    EarlyXPlanes --> any7
    CrewedOrbitAdv --> any7
    any8((ANY)) --> EarlySpacePlanes
    CrewedOrbitEarly --> any8
    CrewedOrbitEarly -.-> any8
    EarlyLunarProbes --> EarlyInnerPlanetProbes
    any9((ANY)) --> CrewedLunar
    CrewedOrbit --> any9
    CrewedOrbitEarly --> any9
    any10((ANY)) --> CrewedLunar
    UncrewedLunarSurface -.-> any10
    UncrewedLunarSurface --> any10
    any11((ANY)) --> EarlyEarthSpaceStation
    CrewedOrbitAdv -.-> any11
    CrewedOrbitAdv --> any11
    EarlySpacePlanes -.-> any11
    EarlySpacePlanes --> any11
    EarlyInnerPlanetProbes --> MarsSurfaceExp
    EarlyInnerPlanetProbes --> VenusSurfaceExp
    EarlyInnerPlanetProbes --> SmallBodiesFlyby
    SmallBodiesFlyby --> MercuryExploration
    SmallBodiesFlyby --> AsteroidExploration
    EarlyInnerPlanetProbes --> JupiterObservation
    EarlyInnerPlanetProbes --> SaturnObservation
    EarlyInnerPlanetProbes --> OuterPlanetFlyby
    OuterPlanetFlyby --> OuterGasGiantSurvey
    OuterPlanetFlyby --> PlutoLandings
    c_RepeatMoonLandingCrew(["Contract: Crewed Targeted Moon Landing"]) --> EarlyLunarHabitation
    any12((ANY)) --> EarlyLunarHabitation
    EarlyEarthSpaceStation -.-> any12
    EarlyEarthSpaceStation --> any12
    CrewedLunar --> CrewedMarsExp
    c_roverMars(["Contract: Mars Rover"]) --> CrewedMarsExp
    c_CollectSecondGenerationStationScience(["Contract: Collect Second Generation Station Science"]) --> CrewedMarsExp
```
 
| Program | Duration (y) | Slots | Requirements | Objectives |
|---|---|---|---|---|
| **X-Plane Research** | 9 | 2 | — | Complete X-Planes (Mach 2 Supersonic) and X-Planes (Karman Line) contracts. |
| **Early Rocket Development** | 6 | 2 | — | Complete Karman Line, Reach a Suborbital Trajectory & Return (uncrewed), In Space Control, and In Space Ignition contracts. |
| **Suborbital Research** | 6 | 2 | — | Complete Karman Line, Film Return, Bio Return, and Advanced Bio Return contracts. |
| **Early Satellites (Light)** | 4 | 2 | Complete Suborbital Rocket Development program. | Launch the first satellite, a science sat, an atmospheric analysis sat, the first sat in a polar orbit, and the first solar powered sat. |
| **Early Satellites (Heavy)** | 5 | 3 | Complete Suborbital Rocket Development program. | Complete the First Satellite (30 kg), First Biological Satellite (400 kg) or First Polar Satellite (400 kg), and First Science Satellite (1000 kg) contracts. |
| **Early Earth Observation Satellites** | 4 | 1 | Complete Early Satellites program | Launch satellites to photograph the Earth, analyze weather, measure solar wind and cosmic rays, and determine the extent of the magnetosphere. |
| **Operational Earth Observation** | 4 | 1 | Complete the Early Earth Observation Program | Launch more capable Earth Observation satellites to further our understanding of Earth. |
| **Advanced Earth Observation** | 4 | 1 | Complete the Operational Earth Observation program. | Establish Geostationary monitoring and Multi-spectral Earth Resources networks. |
| **Early Commercial Applications** | 4 | 1 | Complete Early Satellites program | Launch the first commercial-use satellites and build a satellite communication network. |
| **First Generation Commercial Applications** | 3.5 | 1 | Complete the Early Commercial Applications Program | Complete a First Generation Commercial Satellite Communications Network. |
| **Second Generation Commercial Applications** | 3 | 1 | Complete the First Generation Commercial Applications Program | Complete a Second Generation Commercial Satellite Communications Network. |
| **Third Generation Commercial Applications** | 5 | 1 | Complete the Second Generation Commercial Applications Program | Complete a Third Generation Commercial Satellite Communications Network. |
| **Early Lunar Probes** | 4 | 2 | Achieve orbit of the Earth | Complete the lunar flyby, lunar impact, and lunar orbit contracts. |
| **Uncrewed Lunar Surface Exploration** | 5 | 2 | Complete the Early Lunar Probes program | Land probes on the Moon. |
| **Crewed Orbit** | 4 | 3 | Complete one of the Early Satellites Programs | Complete the program by putting an astronaut into orbit and returning them. |
| **Advanced Crewed Orbit** | 4 | 3 | Complete Crewed Orbit Program | Complete the program by successfully docking 2 craft. |
| **Early Space Planes** | 4 | 3 | Complete either the X-Plane Research or the Advanced Crewed Orbit program, and have accepted or completed the Crewed Orbit program. | Complete the program by successfully docking a spaceplane to another vessel in orbit. |
| **Early Inner Planet Probes** | 7 | 2 | Complete the Early Lunar Probes program. | Orbit Venus and Mars. |
| **Crewed Lunar Exploration** | 12 | 4 | Complete the Crewed Orbit program, and have accepted or completed the Uncrewed Lunar Surface Exploration program. | Send crew to flyby, orbit, and land on the Moon. |
| **Early Earth Space Stations** | 13 | 4 | Have accepted or completed the Advanced Crewed Orbit or the Early Space Planes program. | Complete the Multi-Week and Multi-Month Space Habitation experiments. |
| **Mars Surface Exploration** | 8 | 3 | Complete the Early Inner Planet Probes program. | Complete the program by sending a rover to Mars. |
| **Venus Surface Exploration** | 8 | 3 | Complete the Early Inner Planet Probes program. | Land a probe on Venus. |
| **Small Bodies Flyby** | 10 | 2 | Complete the Early Inner Planet Probes program. | Do flybys of Mercury, Ceres, or Vesta. You will need to do at least two of the three. |
| **Mercury Exploration** | 8 | 3 | Complete the Small Bodies Flyby program. | Orbit and land on Mercury. |
| **Asteroid Exploration** | 10 | 2 | Complete Small Bodies Flyby | Orbit Ceres and Vesta, and perform landings on both asteroids. |
| **Jupiter Observation** | 8 | 3 | Complete the Early Inner Planet Probes program. | Orbit Jupiter and flyby at least two Galilean moons. |
| **Saturn Observation** | 10 | 3 | Complete the Early Inner Planet Probes program. | Send an orbiter to Saturn, an atmospheric probe to Titan or Saturn, and flyby two more moons in addition to Titan. |
| **Outer Planet Flyby** | 18 | 2 | Complete the Early Inner Planet Probes program. | Flyby at least four of the outer planets. |
| **Outer Gas Giant Survey** | 18 | 4 | Complete the Outer Planet Flyby program. | Orbit Uranus and Neptune, flyby some of their Moons and send an atmospheric probe to at least one of them. |
| **Plutonian Landings** | 21 | 4 | Complete the Outer Planet Flyby program. | Land on Pluto and Charon. |
| **Early Lunar Habitation** | 8 | 4 | Complete longer stays and advanced science on the Moon, culminating in a 6-month long-term habitation project. | Send crew to stay on the Moon for long-term operations. |
| **Crewed Mars Exploration** | 12 | 6 | Complete Crewed Lunar Program, and Collect Second Generation Station Science from the Early Station Program. | Send crew to orbit Mars and land crew on either Phobos or Mars. |
 