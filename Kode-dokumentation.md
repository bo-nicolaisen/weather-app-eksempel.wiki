# Global variables
##  dayData
    Array med data for hver time.
    Properties:
    hour: number, time tal for data.
    temperature: number. fra data.
    feelsLike: number, feels like temp fra data.
    sunHeight: numver, fra 0.0 til 1 - solhøjde.
    windSpeed: number, vind hastighed fra data.
    windDirection: nunmer, vind retning i grader. 
    weatherCode: number, fra data baseret på int. weather codes.

## weekData
    Array med data objekter for hver dag.
    Properties:
    temperature: number. fra data.
    feelsLike: number, feels like temp fra data.
    windSpeed: number, vind hastighed fra data.
    windDirection: nunmer, vind retning i grader. 
    weatherCode: number, fra data baseret på int. weather codes.

## myApp
    DOM tag til app view. HTML element
## currentViewTime
    bruges af dayview for at genere time view, modififeres af swipe funktionen. number mellem 0 og 23.

# Functions

## initApp()
    Kalder buildLoadingScreen(), opdaterer myApp med dom elementet med id "myApp" og kalder fetchData().

## fetchData()
    Henter data fra open-meto API. [**HER**](https://open-meteo.com/en/docs).

## dataConversion(rawData)
    Modtager rawData.
    Sender rawData til makeWeekData() og opdaterer weekData med resultatet.
    Sender rawData til makeDaydata() og opdaterer dayData med resultatet.
    Opdaterer currentViewTime til 0.
    Kalder buildDayView()

## makeWeekData()
    Kræver modtaget data.
    Omsætter modtaget data til formatet beskrevet i weekData her over.
    Returnerer formateret data.

## makeDayData()
    Kræver modtaget data.
    Omsætter modtaget data til formatet beskrevet i weekData her over.
    Returnerer formateret data.

## buildDayView()

## buildWeekView()

## swipeDetection()
