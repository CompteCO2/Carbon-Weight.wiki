# Class: default

## Type aliases

### Types

Ƭ **Types**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `DataE` | `DataE` |
| `HeaterE` | `HeaterE` |
| `HouseE` | `HouseE` |
| `HouseT` | `HouseT` |
| `YearE` | `YearE` |

#### Defined in

[house/index.ts:11](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L11)

## Table of contents

### Constructors

- [constructor](house.default.md#constructor)

### Properties

- [avgEmission](house.default.md#avgemission)
- [avgEmissionByHouse](house.default.md#avgemissionbyhouse)
- [data](house.default.md#data)
- [dataSet](house.default.md#dataset)
- [emissionFromStudy](house.default.md#emissionfromstudy)

### Methods

- [computeStudy](house.default.md#computestudy)
- [getData](house.default.md#getdata)
- [getDataset](house.default.md#getdataset)
- [getEmissionAvg](house.default.md#getemissionavg)
- [getEmissionAvgByHouse](house.default.md#getemissionavgbyhouse)
- [getEmissionConsumed](house.default.md#getemissionconsumed)
- [getEmissionEstimated](house.default.md#getemissionestimated)
- [build](house.default.md#build)

## Constructors

### constructor

• **new default**(`dataSet`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `dataSet` | `DataE` |
| `data` | `DataI` |

#### Defined in

[house/index.ts:44](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L44)

## Properties

### avgEmission

• `Private` **avgEmission**: `undefined` \| `number`

#### Defined in

[house/index.ts:36](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L36)

___

### avgEmissionByHouse

• `Private` **avgEmissionByHouse**: `undefined` \| `number`

#### Defined in

[house/index.ts:37](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L37)

___

### data

• `Private` **data**: `DataI`

#### Defined in

[house/index.ts:41](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L41)

___

### dataSet

• `Private` **dataSet**: `DataE`

#### Defined in

[house/index.ts:42](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L42)

___

### emissionFromStudy

• `Private` **emissionFromStudy**: `undefined` \| { `apartmentEmission`: `number` ; `houseEmission`: `number`  }

#### Defined in

[house/index.ts:38](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L38)

## Methods

### computeStudy

▸ `Private` **computeStudy**(`study`): `Object`

Return the total co2 estimation from house/apartment study in kgCO2e/year.

**`warning`**
Implementation is defined as a lazy singleton that compute only once.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `study` | `ConsumptionFactorsT` | the raw study data |

#### Returns

`Object`

The estimated co2 emission in kgCO2e/year

| Name | Type |
| :------ | :------ |
| `apartmentEmission` | `number` |
| `houseEmission` | `number` |

#### Defined in

[house/index.ts:163](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L163)

___

### getData

▸ **getData**(): `DataI`

Return constants data loaded

#### Returns

`DataI`

constant data loaded

#### Defined in

[house/index.ts:74](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L74)

___

### getDataset

▸ **getDataset**(): `DataE`

Return dataset name

#### Returns

`DataE`

constant dataset loaded

#### Defined in

[house/index.ts:81](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L81)

___

### getEmissionAvg

▸ **getEmissionAvg**(): `number`

Return the average co2 estimation from housing heating in kgCO2e/year (per person).

**`warning`**
Implementation is defined as a lazy singleton that compute only once.

#### Returns

`number`

The estimated co2 emission in kgCO2e/year (per person)

#### Defined in

[house/index.ts:219](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L219)

___

### getEmissionAvgByHouse

▸ **getEmissionAvgByHouse**(): `number`

Return the average co2 estimation from housing heating in kgCO2e/year (per house-apartment).

**`warning`**
Implementation is defined as a lazy singleton that compute only once.

#### Returns

`number`

The estimated co2 emission in kgCO2e/year (per house-apartment), -1 if information is not available.

#### Defined in

[house/index.ts:252](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L252)

___

### getEmissionConsumed

▸ **getEmissionConsumed**(`consumptions`, `heater`): `number`

Compute the co2 emission consumed in kgCO2e from a list of consumed ressources
Negative values are allowed (this could be due to energy provider correction)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `consumptions` | `number`[] | list consumptions made in unit depending on heater type |
| `heater` | `HeaterE` | type of heater in use |

#### Returns

`number`

the real emission consummed from bills consumptions in kgCO2e
-1 in case of error (constants not available from dataset)

#### Defined in

[house/index.ts:94](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L94)

___

### getEmissionEstimated

▸ **getEmissionEstimated**(`house`): `number`

Compute the CO2 emissions estimation for a house in kgCO2e/year

**`description`**
We compute here the CO2e emission estimation from heating housing with this simple computation:
- Emission = Surface * ConsumptionFactor * CombustibleFactor * ClimateCoef
- [kgCO2e/year] = [m²] * [kWh/(m².year)] * [kgCO2e/kW] * Cste

If the region or region correction factor is not found - ClimateCoef = 1 is applied.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `house` | `HouseT` | the house |

#### Returns

`number`

  the estimated house emissions in kgCO2e/year
  -1 in case of error (constants not available from dataset)

#### Defined in

[house/index.ts:122](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L122)

___

### build

▸ `Static` **build**(`dataset`): [`default`](house.default.md)

Create new instance from dataset

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dataset` | `DataE` | the dataset to be used with this calculator |

#### Returns

[`default`](house.default.md)

new House calculator - Throw error if dataset not loaded.

#### Defined in

[house/index.ts:60](https://github.com/CompteCO2/Carbon-Weight/blob/5a2d1de/src/house/index.ts#L60)
