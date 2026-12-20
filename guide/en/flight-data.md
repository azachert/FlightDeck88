[FlightDeck88 documentation](README.md)

# Configure flight data

Choose where FlightDeck88 looks for aircraft, which service supplies the data, and how the dashboard displays it.

## Set a reference point

The reference point is the center of the flight search. On first launch, FlightDeck88 can use Windows location access to select a nearby airport. To set or change the center yourself, open **Settings** → **Reference point**.

| Use | Steps |
| --- | --- |
| An airport code | Select **Airport**. Enter a three-letter IATA code such as `WRO` or a four-letter ICAO code such as `EPWR`. Select **Search** or press **Enter**. |
| A point on the map | Select **Map location**, then click the map to set the point. Use **+** and **−** to zoom. |
| Geographic coordinates | Select **Map location**. Enter latitude and longitude in decimal degrees, separated by a comma. Select **Show** or press **Enter**. You can use coordinates even when map tiles are unavailable. |

![Map location selected with example coordinates and the Show button](../screenshots/reference-point.png)

*Enter latitude first, then longitude. A minus sign indicates south or west.*

## Choose a flight data provider

Under **Settings** → **Flight data**, select **ADS-B** to use the default online feed. It requires no API token.

To use your Flightradar24 API plan, enter an **FR24 API token**, select **FR24**, and review the cost prompt before approving. The app keeps the token in memory and requests approval again in a new session. Select **ADS-B** to switch back.

> [!IMPORTANT]
> FR24 requests may incur charges under your API plan. FlightDeck88 requests positions every 120 seconds and after you save a new reference point. Billing covers the rectangle around the 200 km search radius.

## Set units and airport labels

| Setting | Options |
| --- | --- |
| Distance | **mi** or **km**. |
| Speed and altitude | **kt / ft** or **km/h / m**, independently of the distance setting. |
| Airport labels | **IATA**, **ICAO**, or **Names**, when the feed supplies those details. |
| Search radius | Fixed at 200 km, approximately 124 mi, around the reference point. |

## Test an alert

Under **Settings** → **Flight data**, select **Test alert** next to **7x00 alerts**. FlightDeck88 shows sample aircraft and highlights a simulated **7700** emergency for 10 seconds. Select **End test** to return sooner.

The test works without a reference point, an FR24 token, or a connected display.

![FlightDeck88 displaying three sample aircraft with a highlighted 7700 alert](../screenshots/test-alert.png)

*The **TEST** status identifies the sample data. The red row shows the simulated emergency.*
