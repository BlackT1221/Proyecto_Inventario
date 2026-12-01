1. **Migración con Alembic:** Crear el modelo `Usuario`, registrarlo en `alembic/env.py` y ejecutar `alembic revision --autogenerate` + `alembic upgrade head` sin borrar el archivo `.db`.
2. **Protección de Rutas de Negocio:**
   - En `routers/mecanicos.py`: Proteger `POST /mecanicos` y `DELETE /mecanicos/{id}` inyectando `usuario: UsuarioModel = Depends(requerir_gerente)`.
   - En `routers/ordenes.py`: Proteger `POST /ordenes` y `PATCH /ordenes/{id}` exigiendo cualquier usuario autenticado (`usuario: UsuarioModel = Depends(obtener_usuario_actual)`), y restringir `DELETE /ordenes/{id}` únicamente para gerentes (`Depends(requerir_gerente)`).
3. **Sustentación en Swagger UI:**
   - Registrar dos usuarios en `/auth/registro`: uno con `rol: "gerente"` y otro con `rol: "mecanico"`.
   - Mostrar en DBeaver / SQLite Viewer que la columna `password_hash` contiene el hash `bcrypt` ilegible y no la contraseña en texto plano.
   - Iniciar sesión desde el botón **Authorize** de Swagger con el usuario `"mecanico"`, intentar eliminar una orden o crear un mecánico y evidenciar el rechazo **`403 Forbidden`**.
   - Cerrar sesión en **Authorize**, autenticarse con el usuario `"gerente"` y demostrar la ejecución exitosa **`200/201/204`**.