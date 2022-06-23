# Class: default

## Type aliases

### Types

Ƭ **Types**: `Object`

#### Type declaration

| Name        | Type        |
| :---------- | :---------- |
| `AirportI`  | `AirportI`  |
| `AirportsI` | `AirportsI` |
| `DataE`     | `DataE`     |
| `FlightI`   | `FlightI`   |
| `HaulE`     | `HaulE`     |
| `SeatE`     | `SeatE`     |

#### Defined in

[flight/index.ts:16](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L16)

## Functions

### getAirports

▸ `Const` **getAirports**(): `AirportsI`

Return the available airports

#### Returns

`AirportsI`

constant data loaded

#### Defined in

[flight/index.ts:38](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L38)

---

### getDistance

▸ `Const` **getDistance**(`fromLat`, `fromLon`, `toLat`, `toLon`): `number`

Compute distance in Km from longitude and lattitude using the haversine formula.

**`description`** the law of haversine in brief:
Given a unit sphere, a "triangle" on the surface of the sphere is defined by the great circles
connecting three points u, v, and w on the sphere.
If the lengths of these three sides are a (from u to v), b (from u to w), and c (from v to w),
and the angle of the corner opposite c is C, then the law of haversines states:

hav(c) = hav(a - b) + sin(a) _ sin(b) _ hav(C)

Since this is a unit sphere, the lengths a, b, and c are simply equal to the angles (in radians)
subtended by those sides from the center of the sphere (for a non-unit sphere,
each of these arc lengths is equal to its central angle multiplied by the radius R of the sphere).

#### Parameters

| Name      | Type     | Description                         |
| :-------- | :------- | :---------------------------------- |
| `fromLat` | `number` | Lattitude of the point of departure |
| `fromLon` | `number` | Longitude of the point of departure |
| `toLat`   | `number` | Lattitude of the point of arrival   |
| `toLon`   | `number` | Longitude of the point of arrival   |

#### Returns

`number`

the distance in Km

#### Defined in

[flight/index.ts:64](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L64)

## Table of contents

### Constructors

- [constructor](flight.default.md#constructor)

### Properties

- [avgEmission](flight.default.md#avgemission)
- [avgEmissionByPassenger](flight.default.md#avgemissionbypassenger)
- [data](flight.default.md#data)
- [dataSet](flight.default.md#dataset)

### Methods

- [getData](flight.default.md#getdata)
- [getDataset](flight.default.md#getdataset)
- [getEmissionAvg](flight.default.md#getemissionavg)
- [getEmissionAvgByPassenger](flight.default.md#getemissionavgbypassenger)
- [getEmissionEstimated](flight.default.md#getemissionestimated)
- [getHaulFactor](flight.default.md#gethaulfactor)
- [build](flight.default.md#build)

## Constructors

### constructor

• **new default**(`dataSet`, `data`)

#### Parameters

| Name      | Type         |
| :-------- | :----------- |
| `dataSet` | `ADEME_2022` |
| `data`    | `DataI`      |

#### Defined in

[flight/index.ts:90](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L90)

## Properties

### avgEmission

• `Private` **avgEmission**: `undefined` \| `number`

#### Defined in

[flight/index.ts:85](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L85)

---

### avgEmissionByPassenger

• `Private` **avgEmissionByPassenger**: `undefined` \| `number`

#### Defined in

[flight/index.ts:86](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L86)

---

### data

• `Private` **data**: `DataI`

#### Defined in

[flight/index.ts:87](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L87)

---

### dataSet

• `Private` **dataSet**: `ADEME_2022`

#### Defined in

[flight/index.ts:88](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L88)

## Methods

### getData

▸ **getData**(): `DataI`

Return the current data constants loaded

#### Returns

`DataI`

constant data loaded

#### Defined in

[flight/index.ts:117](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L117)

---

### getDataset

▸ **getDataset**(): `ADEME_2022`

Return the inner data set name

#### Returns

`ADEME_2022`

constant data loaded

#### Defined in

[flight/index.ts:124](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L124)

---

### getEmissionAvg

▸ **getEmissionAvg**(): `number`

Return the average co2 estimation in peq.kgCO2e/year (per person).

**`description`**
This constant is the ratio totalEmission/#people

#### Returns

`number`

The average co2 emission in peq.kgCO2e/year (per person).

#### Defined in

[flight/index.ts:197](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L197)

---

### getEmissionAvgByPassenger

▸ **getEmissionAvgByPassenger**(): `number`

Return the average co2 estimation in peq.kgCO2e/year (per passenger).

**`description`**
This constant is the ratio totalEmission/#passenger

#### Returns

`number`

The average co2 emission in peq.kgCO2e/year (per passenger).

#### Defined in

[flight/index.ts:213](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L213)

---

### getEmissionEstimated

▸ **getEmissionEstimated**(`travel`, `nbFlights`): `number`

Compute the co2 emissions from air travels in kgCO2e/year

**`description`**
Firstly the distances are calculated between the airports selected, then we
use the factor emission expressed in kgCO2e/peq.km (peq = person equivalent) to
get our first estimation per equivalent person:

- Emission = Distance \* Factor
- [kgCO2e/year] = [Km/year] \* [kgCO2e/km]

Finally, we add a factor depending on the class of the seat taken
(economy class, business class, first class).

#### Parameters

| Name        | Type      | Description                       |
| :---------- | :-------- | :-------------------------------- |
| `travel`    | `FlightI` | -                                 |
| `nbFlights` | `number`  | the number of flight made a year. |

#### Returns

`number`

the estimated flight emissions for the passengers in kgCO2e
-1 in case of error (e.g. missing IATA airport)

#### Defined in

[flight/index.ts:162](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L162)

---

### getHaulFactor

▸ **getHaulFactor**(`distance`): `number`

Retrieve the emission factor from the flight distance

#### Parameters

| Name       | Type     | Description                  |
| :--------- | :------- | :--------------------------- |
| `distance` | `number` | distance of the flight in Km |

#### Returns

`number`

emission factor in kgCO2e/peq.km

#### Defined in

[flight/index.ts:133](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L133)

---

### build

▸ `Static` **build**(`dataset`): [`default`](flight.default.md)

Create a calculator instance from dataset

#### Parameters

| Name      | Type         |
| :-------- | :----------- |
| `dataset` | `ADEME_2022` |

#### Returns

[`default`](flight.default.md)

new House calculator - Throw error if dataset not loaded.

#### Defined in

[flight/index.ts:103](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/flight/index.ts#L103)
