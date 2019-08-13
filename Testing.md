### Project requirement:
60% code coverage (function and line)

### Testing workflow:
`cd` into relevant folder (`client`/`server`)

**Client (using jest):**

`npx jest --coverage`

**Server (using mocha/chai/istanbul):**

`npx nyc --reporter=text mocha`

