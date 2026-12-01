# Kinship terminology across societies

Each row in `data.csv` describes one of **856 societies** in the Ethnographic Atlas. D-PLACE links the Atlas records to information about each society’s language, location and environment. The sample includes societies assigned to one of Murdock’s six types of cousin terminology. For example, some languages use the same term for a cousin and a sibling. Others distinguish cousins on the mother’s and father’s sides. [D-PLACE 3.3.0](https://doi.org/10.5281/zenodo.18229037) · [Atlas classification](https://d-place.org/parameters/EA027)

A blank cell means the information is missing. A label such as `No agriculture` means the source recorded the activity as absent.

## Society and kinship

| Column | What it tells you |
|---|---|
| `society`, `society_id` | The society’s name and its unique Atlas ID. |
| `kinship_type` | The pattern of cousin terms in the society’s language. The six Atlas labels are Hawaiian, Eskimo, Iroquois, Sudanese, Crow and Omaha. |
| `focal_year` | The main year the ethnographic description refers to. Negative years indicate BCE. |
| `latitude`, `longitude`, `region` | The society’s reference location in decimal degrees and its geographic region in D-PLACE. |
| `language_family` | The family of the society’s language according to Glottolog. A label such as “Tiwi (isolate)” identifies a language with no known relatives. |

## Economy and subsistence

| Column | What it tells you |
|---|---|
| `agriculture_share`, `hunting_share`, `gathering_share`, `fishing_share`, `animal_husbandry_share` | How much the society relied on growing crops, hunting, gathering wild foods, fishing and raising animals, respectively. Each share is a percentage range such as 6–15%. |
| `agricultural_intensity` | How people grew crops, from occasional planting to intensive cultivation with irrigation. Includes societies without agriculture. |
| `metalworking_specialization` | Whether metalworking was widespread, done by specialists, industrial, or absent or unimportant. |

## Social and political organization

| Column | What it tells you |
|---|---|
| `social_stratification` | How the Atlas describes class divisions, such as differences in wealth or a division between nobles and commoners. |
| `political_levels_above_community` | Number of levels of political authority above the local community (0–4). Zero means the community governed itself. |
| `slavery` | Whether slavery was recorded as present or as absent or rare. |
| `agricultural_division_of_labour` | How women and men shared agricultural work, where agriculture was practiced. |
| `descent_rule` | How people trace descent. For example, patrilineal descent follows the father’s line, matrilineal descent follows the mother’s line, and bilateral descent recognizes relatives through both parents. The column keeps all seven Atlas categories. [EA043](https://d-place.org/parameters/EA043) |
| `postmarital_residence` | Where spouses usually live after marriage. For example, patrilocal means near the husband’s male paternal kin, matrilocal means near the wife’s female maternal kin, and neolocal means the couple establishes a home independently of either family. [EA012](https://d-place.org/parameters/EA012) |
| `first_cousin_marriage` | Which first cousins a person is allowed to marry. The Atlas rules are grouped as `None permitted`, `Some permitted` or `All permitted`. “Some” means that permission depends on which relatives connect the cousins. [EA023](https://d-place.org/parameters/EA023) |

## Population and settlement

| Column | What it tells you |
|---|---|
| `society_population` | Estimated number of people in the society as a whole. Some estimates cover only a subgroup. |
| `community_size` | Size of local communities, recorded in population bands. The largest bands indicate the presence of towns or cities. |
| `settlement_pattern` | How often people moved and how they lived, for example in seasonal camps, scattered homesteads or permanent villages. |

## Ecology and environment

These measures describe the society’s reference location. The climate estimates use the period 1900–1949.

| Column | What it tells you |
|---|---|
| `mean_annual_temperature_c` | Average temperature over the year, in °C. |
| `annual_precipitation_mm` | Average total precipitation per year, in millimetres. |
| `seasonal_temperature_variance_c2` | How much monthly mean temperatures vary across the year, in °C². Larger values mean stronger seasonal differences. |
| `precipitation_predictability` | How predictable precipitation is, from 0 to 1. Both steady rainfall and a regularly recurring rainy season can give high values. |
| `monthly_net_primary_production` | Net carbon taken up by plants each month, in grams of carbon per square metre. |
| `mammal_species_richness` | Estimated number of mammal species living around the location. |

## Technology and material culture

| Column | What it tells you |
|---|---|
| `animal_drawn_plough` | Whether people used animals to pull ploughs and whether the Atlas dates this practice to before or after outside contact. |
| `main_domestic_animals` | The main livestock kept, such as cattle, sheep or pigs. |
| `house_ground_plan` | The shape of a typical dwelling seen from above, such as circular or rectangular. |
| `boat_building` | Whether people built boats locally. The Atlas excludes simple rafts and floats. |
