# Функціональність OpenWeatherMap API 

Доступ до поточних даних про погоду для будь-якого місця на Землі, включаючи понад 200 000 міст! Поточна погода часто оновлюється на основі глобальних моделей та даних з більш ніж 40 000 метеорологічних станцій. Дані доступні у форматі JSON, XML або HTML. Для більш детальної інформації [OpenWeatherMap](https://openweathermap.org/current)


**Отримання данних через обгортку pyowm:**

         # Search for current weather in London
         owm = pyowm.OWM(APIKEY)
         observation = owm.weather_at_coords(32, 65)
         w = observation.get_weather()
                
         # Weather details
         w.get_wind()                  # {'speed': 4.6, 'deg': 330}
         w.get_humidity()              # 87 
         w.get_temperature('celsius')  # {'temp_max': 10.5, 'temp': 9.7, 'temp_min': 9.0}


**API response example:**

        { 
            "coord":{"lon":139,"lat":35},
            "sys":{"country":"JP","sunrise":1369769524,"sunset":1369821049},
            "weather":[{"id":804,"main":"clouds","description":"overcast clouds","icon":"04n"}],
            "main":{"temp":289.5,"humidity":89,"pressure":1013,"temp_min":287.04,"temp_max":292.04},
            "wind":{"speed":7.31,"deg":187.002},
            "rain":{"3h":0},
            "clouds":{"all":92},
            "dt":1369824698,
            "id":1851632,
            "name":"Shuzenji",
            "cod":200
        }