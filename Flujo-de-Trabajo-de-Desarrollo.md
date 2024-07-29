# Flujo de Trabajo de Desarrollo
## Ramas Principales
#### 'dev'

* La rama '**dev**' es la rama principal de desarrollo. Todos los cambios y nuevas características deben ser desarrollados y probados en esta rama.

#### 'master'

* La rama '**master**' es la rama de producción. Solo se fusionan los cambios en '**master**' cuando están completamente probados y listos para ser lanzados.

### Proceso de Desarrollo

1. **Crear una Nueva Rama de Funcionalidad**
	* Basar la nueva rama en **dev**.
	* Nombrar la rama de manera descriptiva, por ejemplo, '**feature/nueva-funcionalidad**' o '**bugfix/arreglo-de-bug**'.

	```sh
	git checkout dev
	git pull origin dev
	git checkout -b feature/nueva-funcionalidad
	```

2. **Desarrollar y Probar los Cambios**

	* Implementar la nueva funcionalidad o corrección de errores en la nueva rama.
	* Asegurarse de que todo el código nuevo esté cubierto por pruebas unitarias y/o de integración.
	* Ejecutar todas las pruebas para asegurarse de que no se rompa ninguna funcionalidad existente.

3. **Realizar un Commit de los Cambios**

	* Hacer commits frecuentemente con mensajes descriptivos.

	```bash
	git add .
	git commit -S -m "Implementa nueva funcionalidad"
	```
     **Nota**: Asegúrate de tener configurada tu clave GPG para firmar los commits. Puedes seguir [estas instrucciones](https://docs.github.com/es/authentication/managing-commit-signature-verification/signing-commits "estas instrucciones") para configurar la firma de commits en GitHub.

4. **Actualizar la Rama 'dev' y Hacer un Rebase**

    * Asegurarse de que la rama dev esté actualizada antes de fusionar los cambios.

	```bash
	git checkout dev
	git pull origin dev
	git checkout feature/nueva-funcionalidad
	git rebase dev
	```

5. **Crear un Pull Request a dev**
    * Una vez que la funcionalidad esté completa y probada, crear un pull request desde la nueva rama hacia dev.
    * Asignar revisores para que revisen y aprueben los cambios.

6. **Fusión de Cambios en dev**
      * Después de la aprobación, fusionar los cambios en dev.

7. **Pruebas en la Rama dev**
     * Ejecutar pruebas adicionales  en la rama **dev** para asegurarse de que todo funcione correctamente.

8. **Crear un Pull Request a master**
   * Una vez que los cambios en **dev** hayan sido probados y validados, crear un pull request desde **dev** hacia **master**.
   * Este pull request debe ser aprobado antes de fusionar y debe pasar los QA.

9. **Fusión de Cambios en 'master'**
     * Después de la aprobación, fusionar los cambios en **master**.

10. **Despliegue a Producción**
   * Desplegar los cambios desde la rama master a producción.


### Notas Adicionales

 *    **Revisión de Código**: Todos los pull requests deben ser revisados por al menos un miembro del equipo antes de ser fusionados.
 * **Pruebas Automatizadas**: Asegurarse de que todas las pruebas automatizadas pasen antes de fusionar cualquier cambio.
 * **Documentación**: Actualizar la documentación pertinente con cada cambio.

## Referencia Completa

Para más detalles sobre cómo crear y gestionar ramas, consulta la siguiente [documentación](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow "documentación").