---
name: pinball-map-query
description: Query the Pinball Map API to find pinball tables at specific locations in Washington State (Seattle and Spokane regions)
allowed-tools: Bash, Read, Write
---

# Pinball Map Query Skill

This skill enables you to search for pinball tables at locations in Washington State using the Pinball Map API. It helps you find what games are available at arcades and venues in the Seattle and Spokane regions.

## When to Use

- You want to find what pinball machines are at a specific arcade or venue
- You're looking for machines from a particular manufacturer or era
- You need to verify pinball availability before visiting a location
- You're researching pinball games across Washington State locations

## How It Works

This skill uses the Pinball Map public API to:

1. **Search Locations**: Find arcade and venue locations by name (case-insensitive, partial matching supported)
2. **Retrieve Machines**: Get all pinball tables at a matched location
3. **Display Results**: Show machine names, years, manufacturers, and counts

## Usage

To query pinball machines at a location, run:

```bash
python3 pinball_query.py "Location Name"
```

### Examples

```bash
# Search for a specific arcade
python3 pinball_query.py "Seattle Pinball Museum"

# Search with partial names
python3 pinball_query.py "Admiral Pub"

# Search for any location with "Tavern" in the name
python3 pinball_query.py "Tavern"
```

## What You Get

The script returns formatted output showing:
- Location name
- Numbered list of pinball tables
- Year and manufacturer for each machine
- Total count of machines at that location

Example output:
```
Pinball tables at Ice Box Arcade:
==================================================
1. Medieval Madness
   Year: 1997 | Manufacturer: Williams
2. The Addams Family
   Year: 1992 | Manufacturer: Midway
3. Twilight Zone
   Year: 1993 | Manufacturer: Williams
==================================================
Total: 3 tables
```

## Installation & Dependencies

The skill requires:
- Python 3
- The `requests` library

Install requests with:
```bash
pip3 install requests
```

## Coverage

Currently supports locations in:
- **Seattle Region** (western Washington)
- **Spokane Region** (eastern Washington)

## Notes

- Location search is case-insensitive with partial matching support
- If a location isn't found, the tool suggests available locations
- Data comes from the Pinball Map community (may not be 100% current)
- Some locations may have no pinball tables (they're still searchable)

## Reference Files

- `pinball_query.py`: Main Python script for API queries
- `USAGE.md`: Detailed usage guide with advanced examples
