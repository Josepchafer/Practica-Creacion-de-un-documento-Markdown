
# Guía rápida: Cómo cambiar la pasta térmica de un ordenador (PC de sobremesa o portátil)

Realizar un mantenimiento térmico cada 1 o 2 años evita el sobrecalentamiento, reduce el ruido de los ventiladores y alarga la vida útil del procesador.

Es un proceso sencillo que puedes hacer en casa en menos de 30 minutos si sigues las indicaciones con calma y tienes las herramientas adecuadas a mano.

## Herramientas y materiales necesarios
- **Pasta térmica** de calidad (ej. Arctic MX-4, Noctua NT-H1 o Thermal Grizzly Kryonaut).

- *Alcohol isopropílico* (mínimo al 90 %, ideal al 99 %) para limpiar los restos anteriores.

- Paño de microfibra, bastoncillos de algodón o filtros de café (no sueltan pelusa).

- Destornillador de precisión (normalmente de estrella tipo Phillips PH1 o PH0).

- Espátula de plástico (opcional, muchas pastas ya la incluyen).

***Advertencia de seguridad:*** Antes de abrir el equipo, apágalo por completo, desconecta el cable de alimentación (y la batería si es un portátil accesible) y pulsa el botón de encendido durante 5 segundos para descargar la electricidad estática residual.



## Paso a paso
1. **Abre el equipo**: Retira el panel lateral de la torre o los tornillos de la tapa inferior del portátil. Toca una parte metálica sin pintar del chasis antes de manipular componentes internos.

2. **Desmonta el disipador**: Localiza el bloque de refrigeración sobre el procesador (CPU). Desconecta su cable de ventilador de la placa base y afloja los tornillos en cruz (diagonal) poco a poco para no ejercer presión desigual.

3. **Limpia la pasta antigua**: Humedece ligeramente un trozo de paño o bastoncillo con alcohol isopropílico y frota suavemente tanto la superficie metálica del procesador como la base del disipador hasta que queden como un espejo. Deja secar 1 minuto.

4. **Aplica la nueva pasta térmica**: Coloca una pequeña cantidad en el centro del procesador según el tipo de equipo (ver tabla inferior).

5. **Vuelve a montar el disipador**: Colócalo con cuidado sobre el procesador intentando no levantarlo una vez que haga contacto (para evitar burbujas de aire). Atornilla de nuevo en cruz hasta notar el tope firme, sin forzar.

6. **Conecta y comprueba**: Vuelve a enchufar el ventilador a la placa base, cierra la tapa y enciende el equipo.


## Tabla de aplicación según el procesador
|Tipo de procesador|Método recomendado|Cantidad aproximada|
|------------------|------------------|-------------------|
|PC de sobremesa estándar|Punto central|Tamaño de un guisante pequeño|
|Procesador grande / Workstation|Equis (X) o 5 puntos|Líneas finas sin llegar a los bordes|
|Portátil (chip descubierto)|Extendida con espátula|Capa muy fina cubriendo todo el cristal|


## Comprobación de temperatura en terminal (Linux)

Si utilizas un sistema operativo basado en Linux, puedes instalar y ejecutar la herramienta de sensores desde la terminal para verificar que las temperaturas en reposo rondan los 35 °C - 45 °C:

```
sudo apt update && sudo apt install lm-sensors -y
sensors 
```

Puedes consultar comparativas actualizadas de rendimiento térmico en la web oficial de [TechPowerUp](https://www.techpowerup.com/).

![Imagen: Aplicación de pasta térmica en el procesador](https://www.google.com/imgres?q=como%20aplicar%20pasta%20termica&imgurl=https%3A%2F%2Fwww.wikihow.com%2Fimages_en%2Fthumb%2Fb%2Fb5%2FApply-Thermal-Paste-Step-4-Version-2.jpg%2Fv4-460px-Apply-Thermal-Paste-Step-4-Version-2.jpg&imgrefurl=https%3A%2F%2Fes.wikihow.com%2Faplicar-pasta-t%25C3%25A9rmica&docid=Hk3mRGK_jQ4WuM&tbnid=TSmrrDMGwGUU5M&vet=12ahUKEwir_aaMqrSYAxUqP_sDHeSKG3kQnPAOegUIsAEQAA..i&w=460&h=325&hcb=2&ved=2ahUKEwir_aaMqrSYAxUqP_sDHeSKG3kQnPAOegUIsAEQAA)
