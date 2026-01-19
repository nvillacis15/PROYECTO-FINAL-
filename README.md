# PROYECTO-FINAL-
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define DATA_FILE "transacciones.dat"

typedef struct {
    int id;
    int tipo;          // 0 ingreso, 1 gasto
    float monto;
    char categoria[30];
    char descripcion[80];
    char fecha[11];    // YYYY-MM-DD
    int activo;        // 1 activo, 0 eliminado
} Transaccion;

Transaccion tx[500];
int n = 0;

/* ========================= */
void guardar() {
    FILE *f = fopen(DATA_FILE, "w");
    for (int i = 0; i < n; i++) {
        fprintf(f, "%d;%d;%.2f;%s;%s;%s;%d\n",
            tx[i].id, tx[i].tipo, tx[i].monto,
            tx[i].categoria, tx[i].descripcion,
            tx[i].fecha, tx[i].activo);
    }
    fclose(f);
}

void cargar() {
    FILE *f = fopen(DATA_FILE, "r");
    if (!f) return;

    while (fscanf(f, "%d;%d;%f;%29[^;];%79[^;];%10[^;];%d\n",
        &tx[n].id, &tx[n].tipo, &tx[n].monto,
        tx[n].categoria, tx[n].descripcion,
        tx[n].fecha, &tx[n].activo) == 7) {
        n++;
    }
    fclose(f);
}

/* ========================= */
void registrar() {
    tx[n].id = n + 1;

    printf("Tipo (0 ingreso, 1 gasto): ");
    scanf("%d", &tx[n].tipo);

    printf("Monto: ");
    scanf("%f", &tx[n].monto);

    printf("Categoria: ");
    scanf("%s", tx[n].categoria);

    printf("Descripcion: ");
    scanf("%s", tx[n].descripcion);

    printf("Fecha (YYYY-MM-DD): ");
    scanf("%s", tx[n].fecha);

    tx[n].activo = 1;
    n++;

    guardar();
    printf("Guardado con ID %d\n", n);
}

/* ========================= */
void listar() {
    for (int i = 0; i < n; i++) {
        if (tx[i].activo)
            printf("ID:%d | %s | %.2f | %s | %s | %s\n",
                tx[i].id,
                tx[i].tipo ? "GASTO" : "INGRESO",
                tx[i].monto,
                tx[i].categoria,
                tx[i].fecha,
                tx[i].descripcion);
    }
}

/* ========================= */
void filtrar() {
    int tipo, mes, anio;
    float min, max;

    printf("Tipo (-1 cualquiera, 0 ingreso, 1 gasto): ");
    scanf("%d", &tipo);

    printf("Anio (0 cualquiera): ");
    scanf("%d", &anio);

    printf("Mes (0 cualquiera): ");
    scanf("%d", &mes);

    printf("Monto minimo: ");
    scanf("%f", &min);

    printf("Monto maximo: ");
    scanf("%f", &max);

    for (int i = 0; i < n; i++) {
        if (!tx[i].activo) continue;
        if (tipo != -1 && tx[i].tipo != tipo) continue;
        if (tx[i].monto < min || tx[i].monto > max) continue;

        int y, m;
        sscanf(tx[i].fecha, "%d-%d", &y, &m);
        if (anio != 0 && y != anio) continue;
        if (mes != 0 && m != mes) continue;

        printf("ID:%d | %.2f | %s | %s\n",
            tx[i].id, tx[i].monto, tx[i].categoria, tx[i].fecha);
    }
}

/* ========================= */
void resumen() {
    int anio, mes;
    float ing = 0, gas = 0;

    printf("Anio: ");
    scanf("%d", &anio);
    printf("Mes: ");
    scanf("%d", &mes);

    for (int i = 0; i < n; i++) {
        if (!tx[i].activo) continue;
        int y, m;
        sscanf(tx[i].fecha, "%d-%d", &y, &m);
        if (y == anio && m == mes) {
            if (tx[i].tipo == 0) ing += tx[i].monto;
            else gas += tx[i].monto;
        }
    }

    printf("Ingresos: %.2f\n", ing);
    printf("Gastos: %.2f\n", gas);
    printf("Balance: %.2f\n", ing - gas);
}

/* ========================= */
void editar() {
    int id;
    printf("ID a editar/eliminar: ");
    scanf("%d", &id);

    if (id < 1 || id > n || !tx[id-1].activo) {
        printf("No existe\n");
        return;
    }

    printf("1 Monto\n2 Categoria\n3 Descripcion\n4 Fecha\n5 Tipo\n6 Eliminar\n");
    int op;
    scanf("%d", &op);

    if (op == 1) scanf("%f", &tx[id-1].monto);
    else if (op == 2) scanf("%s", tx[id-1].categoria);
    else if (op == 3) scanf("%s", tx[id-1].descripcion);
    else if (op == 4) scanf("%s", tx[id-1].fecha);
    else if (op == 5) scanf("%d", &tx[id-1].tipo);
    else if (op == 6) tx[id-1].activo = 0;

    guardar();
    printf("Actualizado\n");
}

/* ========================= */
int main() {
    cargar();
    int op;

    do {
        printf("\n1 Registrar\n2 Listar\n3 Filtrar\n4 Resumen mensual\n5 Editar/Eliminar\n0 Salir\n");
        scanf("%d", &op);

        if (op == 1) registrar();
        else if (op == 2) listar();
        else if (op == 3) filtrar();
        else if (op == 4) resumen();
        else if (op == 5) editar();

    } while (op != 0);

    guardar();
    printf("Programa finalizado\n");
    return 0;
}
