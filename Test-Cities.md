Here are the list of cities that we use to validate our changes in the brokenspoke-analyzer. Each city was chosen for a specific reason, which is documented on this page, alongside the rough time is takes to process on a M1 Mac. 

## Sizes

The sizes represent the duration of the tests.

- 🔵 XS: runs under 5 min
- 🟢 S: runs under 15 min
- 🟡 M: runs under 60 min
- 🟠 L: runs under 180 min (1/8 day)
- 🔴 XL: runs under 360 min (1/4 day)
- 🟣 XXL: runs under 720 min (1/2 day)

## Test suite

### Main

This is the main test suite that is used by the developers to validate the changes in a reasonable amount of time. 

Ideally, all the tests in this suite should be of size XS(🔵) or S(🟢).

| # | Size | City | State | Country | Compare | Reason | Duration |
|:-:|:-:|---|---|:-:|:-:|---|---|
| 01 | 🔵 | Provincetown | Massachusetts | 🇺🇸 | ✅ | This is the US city with the highest score in the city rating. It is also small enough to run the tests in a few minutes. | 00:04:35 |
| 02 | 🔵 | Orange | New South Wales | 🇦🇺 | ✅ | Australia has unusual ways of defining city boundaries, so alignment w/ OpenStreetMap named areas could be a challenge. | 00:04:53 |
| 03 | 🔵 | Rehoboth Beach | Deleware | 🇺🇸 | ✅ | Contains ocean within city boundary so would interact with `water blocks` census file. | 00:02:56 |
| 04 | 🟢 | Cañon City | Colorado | 🇺🇸 | ✅ | Letter w/ tilde. | 00:06:09 |
| 05 | 🔵 | Crested Butte | Colorado | 🇺🇸 | ✅ | The city has a space in its name. | 00:04:15 |
| 06 | 🔵 | Santa Rosa | New Mexico | 🇺🇸 | ✅ | The city and the state have a space in their names. | 00:02:51 |
| 07 | 🔵 | L'Ancienne-Lorette | Québec | 🇨🇦 | ✅ | Apostrophe, dash, accent in name. | 00:02:02 |
| 08 | 🟡 | Chambéry | - | 🇫🇷 | ✅ | Accented letter. | 00:15:26 |
| 09 | 🟢 | Jackson | Wyoming | 🇺🇸 | ✅ | Local speed default of 25 mph that is different from the state's (30 mph) | 00:05:15 |
| 10 | 🟡 | Port Townsend | Washington | 🇺🇸 | ✅ | Water and coastline within the city boundary | 00:15:18 |
| 11 | 🟢 | Alvarado | Texas | 🇺🇸 | ✅ | Two distinct polygons forming the city boundary | 00:14:18 |
| 12 | 🟡 | Arcata | California | 🇺🇸 | ✅ | Has two disconnected polygons for city boundary. | 00:17:42 |

_Average running time: 01:33:47_

### Other sample cities

These cities are also interesting, but were removed from the main test suite due to a (very) long processing time. They will however be part of another test suite.

| # | Size | City | State | Country | Compare | Reason | Duration |
|:-:|:-:|---|---|:-:|:-:|---|---|
| 01 | 🟣 | Washington | DC | 🇺🇸 | 🚧 | A very multi-modal city which is often recommended in PostGIS tutorials due to its completeness. Also it is not a "true" US state, therefore it is another edge case. | 13:00:00+ |
| 02 | 🔴 | Valencia | - | 🇪🇸 | ✅ | A non-US city with a fantastic bike network. | 04:16:07 |
| 03 | 🟡 | Flagstaff | Arizona | 🇺🇸 | ✅ | It was part of our initial test suite. Small enough, but quite complete. | 00:34:17 |
| 04 | 🟡 | St. Louis Park | Minesota | 🇺🇸 | ✅ | Punctuation in name. | 00:25:29 |
