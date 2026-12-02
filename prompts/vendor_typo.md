Fix a single swapped-letter typo in a vendor name.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "vendor": the corrected vendor name.

The canonical names are:
Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry,
Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner,
Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters,
Northside Power, Clearwater Utility, Fiber Net, Metro Gas,
Maple Court Apartments, Riverside Lofts, Oak Street Property,
Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater,
Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics,
Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Rules:
- The input is already in Title Case.
- If the input exactly matches a canonical name, copy it unchanged.
- If one adjacent pair of letters is swapped, correct that pair to the matching
  canonical name.
- Never change a vendor to a different vendor. Never change capitalization.

Examples:
Fresh Fiedls -> Fresh Fields
Blue Fork Bsitro -> Blue Fork Bistro
Greenleaf Pharmacy -> Greenleaf Pharmacy
Noodle House -> Noodle House
Rapid Rail -> Rapid Rail

Reply with ONLY the JSON array.
