# PROYECTO-PROGRAMACION-
# Función modular que determina la cantidad exacta a pedir por artículo
def calcular_cantidad_a_pedir(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    else:
        return 0
def main():
    inventario = [
        ["ART-001", "Teclado Mecánico", 4, 10],
        ["ART-002", "Mouse Inalámbrico", 15, 12],
        ["ART-003", "Monitor 24 pulgadas", 2, 5],
        ["ART-004", "Cable HDMI 2m", 20, 20],
        ["ART-005", "Memoria USB 64GB", 3, 15]
    ]

    print("              REPORTE DE REABASTECIMIENTO DE INVENTARIO")
    print("=" * 70)
    for articulo in inventario:
        nombre_articulo = articulo[1]
        stock_actual = articulo[2]
        stock_minimo = articulo[3]

        cantidad_pedir = calcular_cantidad_a_pedir(stock_actual, stock_minimo)

        print(f"Artículo: {nombre_articulo:<22} | Cantidad a solicitar: {cantidad_pedir} unidades")

if __name__ == "__main__":
    main()
