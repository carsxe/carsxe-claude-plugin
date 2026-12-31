# CarsXE — Vehicle Dimensions

Get a vehicle's measurements, parking category, and weight class using the CarsXE Vehicle Dimensions API.

## Steps

1. Parse $ARGUMENTS to extract exactly one of these sets:
   - `vin`: 17-character VIN
   - `plate` and `state`: US license plate and 2-letter state code
   - `year`, `make`, `model`, and `trim`: all four are required

   Examples:
   - `/carsxe:dimensions 3TMKB5FNXRM012539` → vin
   - `/carsxe:dimensions 7XER187 CA` → plate=7XER187, state=CA
   - `/carsxe:dimensions 2024 Toyota Tacoma SR5` → year, make, model, trim

2. If no complete set is provided, ask: "Please provide a VIN, a US plate and state, or year, make, model, and trim (e.g., `/carsxe:dimensions 3TMKB5FNXRM012539`)."

3. Make one HTTP GET request with the set the user provided. URL-encode the values, and do not mix sets:

   ```
   GET https://api.carsxe.com/v1/vehicle/dimensions?key=<CARSXE_API_KEY>&vin=<VIN>&source=claude_plugin
   GET https://api.carsxe.com/v1/vehicle/dimensions?key=<CARSXE_API_KEY>&plate=<PLATE>&state=<STATE>&source=claude_plugin
   GET https://api.carsxe.com/v1/vehicle/dimensions?key=<CARSXE_API_KEY>&year=<YEAR>&make=<MAKE>&model=<MODEL>&trim=<TRIM>&source=claude_plugin
   ```

   Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`.

4. Present the results clearly:
   - Vehicle (year, make, model, trim)
   - Length, width, height, wheelbase, and ground clearance (inches); curb weight and GVWR (lbs); cargo volume and bed length if present
   - Body style, size class, parking category, weight class, and passenger capacity
   - Fuel economy and range, EV specs, towing, and payload if present

   A null value or `unknown` means the measurement is not known. Do not guess it.

5. Handle errors gracefully:
   - 409 → the trim matches several styles. Show `trim_options` and ask the user which one to retry with.
   - 404 → no match for the vehicle or plate, or no dimensions for the VIN. Suggest year, make, model, and trim.
   - 403 → vehicle dimensions are not enabled for the account.
   - Auth error → remind the user to set the `CARSXE_API_KEY` environment variable.

## Notes

- Costs 2 credits for a VIN or 7 credits for a plate. A year, make, model, and trim lookup is billed as a Year Make Model call. Only successful lookups are charged.
- For a photo of the plate use `/carsxe:classify`. For full specs use `/carsxe:specs`.
