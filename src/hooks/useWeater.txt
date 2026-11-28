import axios from "axios";
import type { SearchType } from "../types";
import { z } from "zod";
import { useState, useMemo } from "react";

/* import { object, string, number, type InferOutput, parse } from "valibot"; */

// TYPE GUARD O ASSERTION
/* function isWeatherResponse(weather: unknown): weather is Weather {
  return (
    Boolean(weather) &&
    typeof weather === "object" &&
    typeof (weather as Weather).name === "string" &&
    typeof (weather as Weather).main.temp === "number" &&
    typeof (weather as Weather).main.temp_max === "number" &&
    typeof (weather as Weather).main.temp_min === "number"
  );
} */

//ZOD
const Weather = z.object({
  name: z.string(),
  main: z.object({
    temp: z.number(),
    temp_max: z.number(),
    temp_min: z.number(),
  }),
});
export type Weather = z.infer<typeof Weather>;

//// VALIBOT
/* const WeatherSchema = object({
  name: string(),
  main: object({
    temp: number(),
    temp_max: number(),
    temp_min: number(),
  }),
});
type Weather = InferOutput<typeof WeatherSchema>;
 */

const initialState = {
  name: "",
  main: {
    temp: 0,
    temp_max: 0,
    temp_min: 0,
  },
};

export default function useWeather() {
  const [weather, setWeather] = useState(initialState);

  const [loading, setLoading] = useState(false);

  const [notFound, setNotFound] = useState(false);

  const fetchWeather = async (search: SearchType) => {
    const appId = import.meta.env.VITE_API_KEY;
    setLoading(true);
    setWeather(initialState);

    try {
      const geoUrl = `https://api.openweathermap.org/geo/1.0/direct?q=${search.city},${search.country}&limit=1&appid=${appId}`;

      const { data } = await axios.get(geoUrl);

      if (!data.length) {
        console.log("Ciudad no encontrada");
        return;
      }

      ///Comprobar si existe esa ubicacion
      if (data[0]) {
        setNotFound(true);
        return;
      }

      const { lat, lon } = data[0];

      const weatherUrl = `https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&appid=${appId}`;

      // TYPE GUARDS
      /*       const result = isWeatherResponse(weatherResult);
      if (result) {
        console.log(weatherResult.name);
      } else {
        console.log("respuesta esta mal formada");
      } */

      //// ZOD

      const { data: weatherResult } = await axios.get(weatherUrl);
      const result = Weather.safeParse(weatherResult);
      if (result.success) {
        setWeather(result.data);
      }
      ////

      ///valibot
      /*       const result = parse(WeatherSchema, weatherResult);
      console.log(result);

      if (result) {
        console.log(result.name);
      } */
    } catch (error) {
      console.log(error);
    } finally {
      setLoading(false);
    }
  };

  const hasWeatherData = useMemo(() => weather.name, [weather]);

  return {
    weather,
    loading,
    notFound,
    fetchWeather,
    hasWeatherData,
  };
}
