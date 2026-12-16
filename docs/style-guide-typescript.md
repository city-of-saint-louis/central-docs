# TypeScript Style Guide

## Introduction

This guide recommends consistent TypeScript practices. TypeScript code follows
the [JavaScript Style Guide](style-guide-javascript.md) for naming, control
flow, error handling, logging, HTTP requests, and testing. This guide covers
the practices that are specific to TypeScript's type system.

Follow the existing style when editing an established module; use the
recommendations below for new code.

## General TypeScript Guidelines

### Use the project's compiler settings

Run the project's configured type check, lint, and test commands, and fix type
errors rather than working around them. New projects should enable `strict` in
`tsconfig.json`. Don't loosen compiler options in an existing project without
approval.

```json title="Enable strict type checking in new projects"
{
  "compilerOptions": {
    "strict": true
  }
}
```

`strict` turns on checks such as `strictNullChecks` and `noImplicitAny`, which
catch missing values and untyped parameters before the code runs.

### Let the type checker catch mistakes

Write types that describe the data accurately, so the compiler can report
mistakes. Avoid patterns that silence the compiler, such as `any`, type
assertions, and non-null assertions, unless the code has no safer option.

## Naming Conventions

### Use PascalCase for types

Use `PascalCase` for type aliases, interfaces, enums, and classes. Don't add
prefixes such as `I` or `T` to interface and type names.

```typescript title="Name types consistently"
// Incorrect
interface IParcel {
  parcelId: string;
}
type neighborhood_row = { name: string };
enum parcelStatus {
  ACTIVE = "active",
}

// Correct
interface Parcel {
  parcelId: string;
}
type NeighborhoodRow = { name: string };
enum ParcelStatus {
  Active = "active",
}
```

Variables, parameters, and functions follow the `camelCase` rules in the
JavaScript Style Guide.

### Use descriptive names for generic type parameters

A single letter such as `T` is fine for a short, general-purpose generic. Use a
descriptive name with a `T` prefix when a function or type has several
parameters or the meaning is not obvious.

```typescript title="Name generic type parameters clearly"
// Correct: a short, general-purpose helper
function firstOrNull<T>(items: T[]): T | null {
  return items[0] ?? null;
}

// Correct: descriptive names for several parameters
interface PagedResult<TItem, TCursor> {
  items: TItem[];
  nextCursor: TCursor | null;
}
```

## Types and Type Annotations

### Avoid `any`

`any` turns off type checking for a value and every value derived from it. Use
`unknown` for values whose type is not known yet, and narrow the value before
using it.

```typescript title="Use unknown for untrusted values"
// Incorrect
function getParcelId(payload: any): string {
  return payload.parcelId;
}

// Correct
function getParcelId(payload: unknown): string {
  if (
    typeof payload === "object" &&
    payload !== null &&
    "parcelId" in payload &&
    typeof payload.parcelId === "string"
  ) {
    return payload.parcelId;
  }

  throw new CustomError("payload is missing a parcel ID", "INVALID_PAYLOAD");
}
```

The incorrect example compiles even when `payload` has no `parcelId`. The
correct example checks the shape of the value and handles a missing ID as a
meaningful failure.

### Annotate function boundaries and let TypeScript infer the rest

Annotate the parameters and return types of exported functions so the contract
is clear to callers. Let TypeScript infer the types of local variables when the
assigned value makes the type obvious.

```typescript title="Annotate exported functions, not obvious locals"
// Incorrect
export function getWardLabel(ward) {
  const prefix: string = "Ward ";
  return prefix + ward;
}

// Correct
export function getWardLabel(ward: number): string {
  const prefix = "Ward ";
  return prefix + ward;
}
```

The explicit return type also catches mistakes inside the function, such as a
branch that forgets to return a value.

### Prefer `interface` for object shapes and `type` for everything else

Use `interface` to describe the shape of an object. Use `type` for unions,
intersections, function types, and other types an interface cannot express.
Follow the existing choice when a module already uses one consistently.

```typescript title="Choose interface or type by purpose"
// Correct
interface Neighborhood {
  neighborhoodNumber: number;
  name: string;
}

type WardOrUnassigned = number | null;

type ParcelLoader = (parcelId: string) => Promise<Parcel>;
```

For a fixed set of named values, use an enum, as described below.

### Use enums for fixed sets of values

Use an `enum` for a fixed set of related values, such as statuses or
categories. An enum gives the set a single name and lets every use refer to a
member instead of repeating a raw string.

```typescript title="Define allowed values once"
// Incorrect
let status: string = "retired";

// Correct
enum ParcelStatus {
  Active = "active",
  Retired = "retired",
  Pending = "pending",
}

let status = ParcelStatus.Retired;
```

The incorrect example accepts the misspelled value. The correct example limits
`status` to the members of `ParcelStatus`.

### Give enum members explicit string values

Assign a string value to each enum member. Numeric enums take their values from
the order of the members, so adding or reordering members silently changes
values that may already be stored in a database or sent to an API. String
values also make logs and responses readable.

```typescript title="Use string values for enum members"
// Incorrect
enum ParcelStatus {
  Active,
  Retired,
  Pending,
}

// Correct
enum ParcelStatus {
  Active = "active",
  Retired = "retired",
  Pending = "pending",
}
```

Name enum members in `PascalCase`. Choose string values that match the values
used by the database or external service.

### Check external values before treating them as enum members

A string from an API or database is not an enum member until it has been
checked. Compare it against the enum's values instead of asserting its type.

```typescript title="Convert a string to an enum member safely"
// Incorrect
const status = row.status as ParcelStatus;

// Correct
function parseParcelStatus(value: string): ParcelStatus {
  const status = Object.values(ParcelStatus).find(
    (member) => member === value,
  );
  if (status === undefined) {
    throw new CustomError(`unknown parcel status: ${value}`, "INVALID_STATUS");
  }

  return status;
}
```

### Avoid type assertions

A type assertion (`value as Type`) tells the compiler to trust you instead of
checking the value. Narrow the value with a check instead. Reserve assertions
for cases where you know more than the compiler can, and explain why in a
comment.

```typescript title="Narrow instead of asserting"
// Incorrect
const parcel = JSON.parse(rawParcel) as Parcel;

// Correct
const parcel = parseParcel(JSON.parse(rawParcel));
```

`parseParcel` is a function that checks the value and returns a `Parcel` or
throws an error. See
[Validate external data at the boundary](#validate-external-data-at-the-boundary).

### Avoid non-null assertions

The non-null assertion operator (`!`) removes `null` and `undefined` from a type
without checking. Use a guard clause so a missing value is handled explicitly.

```typescript title="Check for a missing value"
// Incorrect
const ward = wardLookup.get(parcelId)!;
loadWard(ward);

// Correct
const ward = wardLookup.get(parcelId);
if (ward === undefined) {
  throw new CustomError(`no ward found for parcel ${parcelId}`, "WARD_NOT_FOUND");
}

loadWard(ward);
```

## Narrowing and Control Flow

### Write type guards for repeated checks

When the same shape check appears in more than one place, move it into a type
guard function that returns `value is Type`.

```typescript title="Reuse a type guard"
// Correct
function isParcel(value: unknown): value is Parcel {
  return (
    typeof value === "object" &&
    value !== null &&
    "parcelId" in value &&
    typeof value.parcelId === "string"
  );
}

if (isParcel(result)) {
  loadParcel(result.parcelId);
}
```

### Use discriminated unions for related shapes

When a value can take one of several shapes, give each shape a shared literal
property and branch on it. Add an exhaustive check so the compiler reports any
case that is not handled.

```typescript title="Handle every case of a discriminated union"
type ParcelLookupResult =
  | { kind: "found"; parcel: Parcel }
  | { kind: "notFound"; parcelId: string }
  | { kind: "error"; message: string };

// Correct
function describeLookup(result: ParcelLookupResult): string {
  switch (result.kind) {
    case "found":
      return `Found parcel ${result.parcel.parcelId}`;
    case "notFound":
      return `No parcel with ID ${result.parcelId}`;
    case "error":
      return `Lookup failed: ${result.message}`;
    default: {
      const unhandled: never = result;
      throw new CustomError(
        `unhandled lookup result: ${JSON.stringify(unhandled)}`,
        "UNHANDLED_CASE",
      );
    }
  }
}
```

If a new `kind` is added to `ParcelLookupResult`, the assignment to `never`
fails to compile until the new case is handled.

## Null, Undefined, and Optional Values

### Model missing values in the type

Use an optional property (`ward?: number`) when a value may be left out. Use
`| null` when the value is always present but may be empty. Don't use both for
the same property unless `undefined` and `null` mean different things, as
described in the JavaScript Style Guide.

```typescript title="Make missing values visible in the type"
// Incorrect
interface ParcelFilter {
  ward: number; // Sometimes missing at runtime.
}

// Correct
interface ParcelFilter {
  // Omitted means all wards; null means parcels with no assigned ward.
  ward?: number | null;
}
```

With `strictNullChecks` enabled, the compiler requires code to handle the
missing cases before using `ward` as a number.

## Objects and Arrays

### Mark values that should not change as `readonly`

Use `readonly` properties and `ReadonlyArray<T>` (or `readonly T[]`) for data
that a function should not modify. This documents intent and lets the compiler
catch accidental changes.

```typescript title="Prevent accidental changes to shared data"
// Incorrect
function getActiveParcels(parcels: Parcel[]): Parcel[] {
  parcels.sort(compareParcelIds);
  return parcels.filter((parcel) => parcel.status === ParcelStatus.Active);
}

// Correct
function getActiveParcels(parcels: readonly Parcel[]): Parcel[] {
  return parcels
    .filter((parcel) => parcel.status === ParcelStatus.Active)
    .sort(compareParcelIds);
}
```

The incorrect example sorts the caller's array in place. With `readonly`, the
compiler rejects that call to `sort`.

### Use utility types instead of repeating shapes

Derive related types with built-in utility types such as `Pick`, `Omit`,
`Partial`, and `Record` instead of copying properties into a new type.

```typescript title="Derive a related type"
// Incorrect
interface ParcelSummary {
  parcelId: string;
  address: string;
}

// Correct
type ParcelSummary = Pick<Parcel, "parcelId" | "address">;
```

When `Parcel` changes, `ParcelSummary` stays in step with it.

## Asynchronous TypeScript

### Declare the resolved type of async functions

Annotate exported async functions with `Promise<T>` so callers know what the
promise resolves to. The `async`/`await` and `Promise.all` guidance in the
JavaScript Style Guide applies unchanged.

```typescript title="Annotate the promise result"
// Correct
export async function getNeighborhoodName(
  neighborhoodNumber: number,
): Promise<string> {
  const neighborhood = await neighborhoodRepository.findByNumber(
    neighborhoodNumber,
  );
  return neighborhood.name;
}
```

## Error Handling

### Narrow caught errors before using them

A `catch` variable has the type `unknown` under strict settings, because any
value can be thrown. Check that it is an `Error` before reading properties such
as `message`.

```typescript title="Check the caught value"
// Incorrect
try {
  await generateEnvExample();
} catch (error: any) {
  logger.error("failed to generate .env.example", { error: error.message });
  throw error;
}

// Correct
try {
  await generateEnvExample();
} catch (error) {
  const message = error instanceof Error ? error.message : String(error);
  logger.error("failed to generate .env.example", { error: message });
  throw error;
}
```

### Don't suppress compiler errors without a reason

Fix type errors rather than suppressing them. When a suppression is unavoidable,
use `// @ts-expect-error` with an explanation instead of `// @ts-ignore`.
`@ts-expect-error` reports an error once the problem is fixed, so the
suppression doesn't outlive its reason.

```typescript title="Explain a necessary suppression"
// Incorrect
// @ts-ignore
legacyMapClient.setLayer(wardLayer);

// Correct
// @ts-expect-error The legacy map client's published types omit setLayer.
legacyMapClient.setLayer(wardLayer);
```

## Imports and Exports

### Use ES module syntax

Use `import` and `export` in TypeScript source files. The compiler converts them
to the module format configured in `tsconfig.json`. Don't use `require()` in
TypeScript files.

### Use type-only imports for types

Use `import type` when an import is used only as a type. This makes the
dependency clear and ensures the import is removed from the compiled output.

```typescript title="Separate type imports"
// Incorrect
import { Parcel, getParcel } from "./parcels";

// Correct
import { getParcel } from "./parcels";
import type { Parcel } from "./parcels";
```

Export only the functions, values, and types that other modules need.

## API Integrations and HTTP Requests

### Validate external data at the boundary

Data from APIs, databases, files, and environment variables is not checked by
the compiler. A generic type argument such as `axios.get<Parcel>()` only
asserts the type; it does not check the response. Validate the data where it
enters the application, then pass typed values to the rest of the code. If the
project already uses a validation library, use it for this.

```typescript title="Check the response before trusting its type"
// Incorrect
const response = await axios.get<Parcel>(`${baseUrl}/parcels`, {
  params: { parcelId },
  timeout: 10000,
});
return response.data;

// Correct
const response = await axios.get<unknown>(`${baseUrl}/parcels`, {
  params: { parcelId },
  timeout: 10000,
});

if (!isParcel(response.data)) {
  throw new CustomError(
    `unexpected response for parcel ${parcelId}`,
    "INVALID_RESPONSE",
  );
}

return response.data;
```

Preserve the capitalization of fields received from external services in the
types that describe them, as described in the JavaScript Style Guide.

## Configuration and Environment Variables

### Parse configuration into a typed object

Read and validate environment variables once, and expose the result as a typed
object. The rest of the application then uses values that are known to be
present and correctly typed.

```typescript title="Build a validated configuration object"
// Incorrect
const timeout = Number(process.env.REQUEST_TIMEOUT);
const baseUrl = process.env.API_BASE_URL as string;

// Correct
interface AppConfig {
  readonly apiBaseUrl: string;
  readonly requestTimeout: number;
}

function loadConfig(): AppConfig {
  const apiBaseUrl = process.env.API_BASE_URL;
  if (!apiBaseUrl) {
    throw new CustomError("API_BASE_URL is not defined", "CONFIGURATION_ERROR");
  }

  const requestTimeout = Number(process.env.REQUEST_TIMEOUT ?? "10000");
  if (!Number.isInteger(requestTimeout) || requestTimeout <= 0) {
    throw new CustomError(
      "REQUEST_TIMEOUT must be a positive integer",
      "CONFIGURATION_ERROR",
    );
  }

  return { apiBaseUrl, requestTimeout };
}
```

The incorrect example asserts that `API_BASE_URL` exists and accepts `NaN` as a
timeout. The correct example fails early with a clear message.

## Comments and Documentation

### Let types document the shape; let comments explain intent

Don't repeat type information in comments. Use TSDoc (`/** ... */`) comments to
describe the purpose, constraints, and side effects of exported functions, but
leave parameter and return types to the type annotations.

```typescript title="Document intent, not types"
// Incorrect
/**
 * @param {string} parcelId - The parcel ID string.
 * @returns {Promise<Parcel>} A promise of a Parcel.
 */
export async function getParcel(parcelId: string): Promise<Parcel> {}

// Correct
/**
 * Loads a parcel from the assessor API. Retired parcels are included.
 *
 * @throws CustomError when the parcel does not exist.
 */
export async function getParcel(parcelId: string): Promise<Parcel> {}
```

## Testing and Test Automation

### Keep test code type-safe

Test files follow the same type rules as application code. Use the test
framework's typed helpers for mocks instead of casting to `any`.

```typescript title="Type a mocked module"
// Incorrect
(axios.get as any).mockResolvedValueOnce({ data: { parcelId: "12345" } });

// Correct
const mockedAxios = jest.mocked(axios);
mockedAxios.get.mockResolvedValueOnce({ data: { parcelId: "12345" } });
```

The mocking, failure-case, and observable-behavior guidance in the JavaScript
Style Guide applies to TypeScript tests.
