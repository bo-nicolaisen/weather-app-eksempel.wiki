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
## fetchData()
## dataConversion()
## makeWeekData()
## makeDayData()
## buildDayView()
## buildWeekView()
## swipeDetection()