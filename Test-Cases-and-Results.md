# Test Cases and Results

## Test DataBases
Stored in databases catalog
* DBallCars.pklz
* DBaudiA4.pklz
* DBaudiB4.pklz
* DBkawasakiGpx.pklz
* DBlandRover.pklz
* DBVWTransporter.pklz
* DBtruckDrivingCabin.pklz
* DBtrucDrivingSoundLoop.pklz
* DBnissanPrimera.pklz
* DBallCarsInOneTrack.pklz
* DBallCars_randomTrack.pklz - all cars + random music or some other tracks
* DBnotCarsTracks.pklz - some music or other sound but not cars engine sounds

***

## Test's
1. DBaudiA4.pklz match audiA4.mp3 - testuojant vienas prie vieno duomenų bazes ir užklausas, visada yra randama
2. Patikrinti kiekvienos atskiros mašinos duomenų bazes su tos pačios mašinos įrašu
3. Patikrinti ar nėra randamas atitikmuo jeigu toje bazėje nėra tokio garso - atitikmuo nėra randamas
4. Patikrinti ar randamas atitikmuo truckCabin vs truckSoundLoop.

5. Patikrinti ar įmanoma aptikti mašinos konkrečios mašinos garsą, duomenų bazėje, kai visos mašinos yra sumergintos į vieną takelį
6. Pabandyti pridėti noise ir patestuoti iki kokio triukšmo lygio vis dar veikia atpažinimas įprastu atveju
7. Patikrinti atvirkštinį variantą. 
8. Pamėginti įvairias šio įrankio konfigūracijas.


| Databases              | Query           | Results                |
| -------------          |:-------------:  | -----:                 |
| DBaudiA4               | audi-a4-2-0-tdi-starting.mp3  | Matched    |
| DBaudiB4               | audiB4.mp3                    | Matched    |
| DBkawasakiGpx          | kawasaki.mp3                  | Matched    |
| DBlandRover            | land-rover-defender.mp3       | Matched    |
| DBVWTransporter        | volkswagen-transporter.mp3    | Matched    |
| DBnissanPrimera        | nissan-primera.mp3            | Matched    |
| DBtruckDrivingCabin    | truck-driving-cabin-noise.mp3 | Matched |
| DBtrucDrivingSoundLoop | truck-driving-sound-loop.mp3  | Matched |
| DBtrucDrivingSoundLoop | truck-driving-cabin-noise.mp3 | No Match |
| DBAudiB4-nissanprimera | nissan-primera.mp3 | No match |
| DBAudiB4-nissanprimera | audiB4.mp3 | No Match |
| DBaudiB4               | audiB4.mp3 | No Match |
| DBallCarsInOneTrack | audi-a4-2-0-tdi-starting.mp3 | No Match |
| DBallCarsInOneTrack | audiB4.mp3 | Matched |
| DBallCarsInOneTrack | nissan-primera.mp3 | No Match |
| DBallCarsInOneTrack | kawasaki.mp3 | No Match |
| DBallCarsInOneTrack | land-rover-defender.mp3 | No Match |
| DBallCarsInOneTrack | volkswagen-transporter.mp3 | No Match |
| DBallCars | audi-a4-2-0-tdi-starting.mp3 | Matched |
| DBallCars | audi-b4.nissan-primera.mp3 | No Match |
| DBallCars | in_one_track/allCars.mp3 | Matched |
| DBallCars | .mp3 | No Match |
| DBallCars | .mp3 | No Match |
| DBallCars | .mp3 | No Match |
| DBallCars | .mp3 | No Match |

* DBallCarsInOneTrack - all sound tracks was trimmed to same lenght and merged with audacity. Lenght 5 seconds.
* DBallCars - all sound tracks was added to same database as join (all car_noise folder)      