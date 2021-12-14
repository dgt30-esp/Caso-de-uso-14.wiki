El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información de cada zona de carga y descarga.

## Evento

- Method: PUT

- URL: {baseUrl}/v1/area

- Actualiza los datos de una zona de carga y descarga
  
  ```json
  {
      "municipalityIneCode":50297,
      "loadingAreaId":2,
      "address":"abcdef",
      "postalCode":1,
      "timetable":"newTimeTable",
      "capacity":0,
      "geoJsonAddress":{
          "type":"Polygon",
          "coordinates":[
              [
                  [-0.864299,41.646176],[-0.864162,41.646250], 
                  [-0.864135,41.646412],[-0.864408,41.646432], 
                  [-0.864453,41.646200],[-0.864299,41.646176]
              ]
          ]
      }
  }
  ```
  
  **\* = Campo requerido**

- municipalityIneCode * (número entero): identificador del municipio donde se genera el evento según el [INE](https://www.ine.es/daco/daco42/codmun/cod_provincia_estandar.htm)

- loadingAreaId * (número entero): identificador de la zona de carga y descarga

- address (texto): dirección de la zona de carga y descarga

- postalCode (número entero): código postal de la zona de carga y descarga

- timetable (texto): horario de la zona de carga y descarga

- capacity (número entero): capacidad de la zona de carga y descarga

- geoJsonAddress: información geoespacial de la zona de carga y descarga
  
  - type (texto): tipo de zona de carga y descarga
  
  - coordinates (número decimal): array de coordenadas de la zona de carga y descarga