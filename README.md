# Football Squad Data with Python Dictionaries

A Python exercise from the SDA & INE Data Science Bootcamp. It turns raw squad data (a list of lists) into structured dictionaries and groups players by position and by country.

## Functions

| Function | Output |
|---|---|
| `convert_players_to_dicts(players_list)` | One dictionary per player |
| `group_players_by_position(players_list)` | `{position: [players]}` |
| `group_players_by_country_and_position(players_list)` | `{country: {position: [players]}}` |

## Files

- `squads_data.py`: the raw squad data (`SQUADS_DATA`).
- `Assignment_1.ipynb` → `Assignment_3.ipynb`: the three steps above, in order.

## Run it

Pure Python with no dependencies. Open the notebooks in Jupyter, or import `squads_data.py` in your own script.

## License

[MIT](LICENSE)
