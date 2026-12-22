<div align="center">

# 🛰️ Nube de puntos CARmorelia

**Un levantamiento de 3.3 millones de puntos que se recorre y se mide desde el navegador.**

[![Abrir el visor 3D](https://img.shields.io/badge/▶_Abrir_el_visor_3D-1f4e5f?style=for-the-badge)](https://reliasdomi.com/nube-puntos-CARmorelia/)

<a href="https://reliasdomi.com/nube-puntos-CARmorelia/"><img src="docs/vista.jpg" alt="Nube de puntos a color de un edificio de techo rojo rodeado de cipreses" width="760"></a>

</div>

## El levantamiento

| | |
|---|---|
| Lugar | Morelia, Michoacán, México |
| Puntos | 3 307 156, a color |
| Extensión | 62 × 62 m |
| Elevación | 1 874 a 1 899 m |
| Coordenadas | métricas (UTM) |

## Qué puedes hacer en el visor

- **Medir** distancias, alturas, áreas, ángulos y volúmenes.
- **Sacar perfiles** del terreno y de los edificios.
- **Recortar** la nube para ver solo una parte.
- **Cambiar** la cantidad de puntos y el sombreado.

Arrastra para girar, usa la rueda para acercarte y haz doble clic para ir a un punto.

## Cómo funciona

La nube está partida en un *octree*: el visor descarga primero una versión gruesa y pide más detalle solo donde miras. Por eso abre rápido y basta un sitio estático, sin servidor propio.

```sh
git clone https://github.com/reliasdomi/nube-puntos-CARmorelia
cd nube-puntos-CARmorelia
python3 -m http.server 8000     # abre http://localhost:8000
```

Hace falta el servidor local porque el navegador bloquea la carga de los datos si abres `index.html` directamente.

## Relacionado

[Árboles georreferenciados](https://github.com/reliasdomi/CARmorelia-arboles-georreferenciados): el inventario del arbolado del mismo predio.

Visor hecho con [Potree](https://github.com/potree/potree) · Levantamiento y publicación: [Rubén Elías](https://reliasdomi.com)
