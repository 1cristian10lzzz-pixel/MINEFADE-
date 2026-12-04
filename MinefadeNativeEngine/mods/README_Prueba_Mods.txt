PRUEBA DE MODS — MINEFADE (FORMATO MFMod V1)

Archivo: Prueba_Mods.mfmod
Repositorio objetivo: MINEFADE- (repositorio antiguo)
Rama: mod/prueba-sistema-mods

INSTALACION
1. Descarga Prueba_Mods.mfmod.
2. Abre Minefade y entra en MODS.
3. Usa Importar mod y selecciona el archivo .mfmod.
4. Comprueba que aparece como "Prueba de Mods".
5. Activalo manualmente. El paquete se instala desactivado por seguridad.
6. Entra en un mundo nuevo para comprobar los cambios de aparicion.
7. Comprueba movimiento, salto, velocidad de criaturas y ritmo del dia.
8. Desactiva el mod y reinicia el mundo para comparar.

CONTENIDO DE LA PRUEBA
- Aparicion moderada de ovejas, vacas, cerdos, aves y conejos.
- Presencia reducida de zombis y esqueletos.
- Ajustes suaves de velocidad del jugador, salto, criaturas y ciclo diurno.

COMPATIBILIDAD Y LIMITES
Este es un perfil de datos MFMod v1, no un paquete ZIP.
Solo utiliza claves que el motor antiguo documenta como compatibles.
No añade bloques, objetos, modelos, texturas, recetas, biomas ni estructuras.
No contiene scripts, bibliotecas ni codigo nativo.
El importador debe dejarlo desactivado hasta que el usuario lo active.

VERIFICACION
El archivo se ha preparado conforme a los campos, limites y rangos documentados en
MinefadeNativeEngine/docs/MF_MOD_FORMAT_V1.md. La validacion automatica local
debe ejecutarse con:
python3 tools/validate_mfmod.py mods/Prueba_Mods.mfmod
