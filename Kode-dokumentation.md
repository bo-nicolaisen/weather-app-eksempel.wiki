# Global variables
##  dayData
    Skriv hvad der ønskes gemt i variablen eks. data fra api... format kommer senere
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
    day: date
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

## BuildLoadingScreen()
    byg et view der fortæller brugeren at vi loader data

## fetchData()
    Henter data fra open-meto API. [**HER**](https://open-meteo.com/en/docs).
    kalder dataConversion med rå data hvis ikke data så kald errerSystem med error message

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
    Omsætter modtaget data til formatet beskrevet i dayData her over.
    Returnerer formateret data.

## buildDayView()
    Bygger day view udfra currentViewTime, dayData og design oplæg fra XD handoff.
    Skal bruge understøttende CSS classes.

## buildWeekView()
    Bygger day view udfra weekData og design oplæg fra XD handoff.
    Skal bruge understøttende CSS classes.


## swipeDetection()
    Et system af event handlers der kan detektere swipe og retning. 
    Skal undersøges hvordan man gør.
