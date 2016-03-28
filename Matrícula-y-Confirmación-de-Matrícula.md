Los procesos de Matrícula y Confirmación de matrícula son procesos que se realizan de forma separadas pudiéndose solapar entre ellos. Ambos pertenecen a una Unidad Orgánica y están enmarcados en un tiempo determinado, es decir, poseen Data de inicio y data fin. Además, pueden estar activo o no. 
**Proceso de Confirmación de Matrícula**
La Confirmación de Matrícula es el proceso donde los estudiantes continuantes confirman sus datos personales, laborales y de las institución. Los especialistas con permiso para realizar la confirmación de matrícula se guían por unos archivos .xls brindados por la institución para determinar la situación académica del mismo y en correspondencia de esto colocar el nivel académico que será asignado al estudiante. 
Deben realizar la confirmación de matrícula los estudiantes ya existentes en la UO que no se hayan graduado.
Para confirmar matrícula cada estudiante debe realizar el pago estipulado a la Confirmación de Matrícula.
**Proceso de Matrícula**
La Matrícula es el proceso en el cual los estudiantes admitidos en el proceso de inscripción hacen la matrícula en la UO. Para ello, los especialista con permiso de realizar matrícula entrarán al sistema los datos del candidato admitido que está matriculándose. Es importante destacar que se deben utilizar los datos del candidato admitido que el sistema posee, pues en el proceso de candidatura fueron entrados en el sistema. 
Una vez iniciada la matrícula se cerrará automáticamente (si se encuentra activo) el proceso de inscripción correspondiente al año académico.
Para matricular cada estudiante debe realizar el pago estipulado a la Matrícula.

  
Tanto en el proceso de Matrícula como en la Confirmación de Matrícula deben quedar almacenado los siguientes datos de los estudiantes:

*Personales*:
+ **Nombre y Apellidos** (*)(Persona): El nombre completo, guardar nombre y cada apellido por separado debido a que es posible que sea necesario solo usar parte de este en los reportes.
+ **Fecha de nacimiento** (*)(Persona): Mostrar un control que permita escoger la fecha de nacimiento.
+ **Edad** (*)(Persona): Esto es un campo requerido pero es redundante. Lo podremos obtener de la fecha de nacimiento. (NEW)
+ **Natural** (*)(Persona): Si nació en Angola se debe seleccionar el municipio donde nació de los que están registrados en el sistema.
+ **País de origen** (*)(Persona): Se debe escoger un país de los existentes en el sistema. (New)
+ **País de residencia** (*)(Persona): Se debe escoger un país de los existentes en el sistema. (New)  
+ **Género** (*)(Persona) : "Feminino" o "Masculino",  usar internamente los códigos `2` y `1` respectivamente y permitir que el usuario escoja uno de los dos.
+ **Estado civil** (*)(Persona): Los posibles valores `Casado`(1),`Soltero`(2),`Divorciado`(3) y `Otro`(4), permitir escoger uno de los anteriores aunque internamente solo se guarde su codificación.
+ **No. de Identidad** (*)(Persona): El número del documento de identidad. Como se manejan varios tipos de documentos de identidad no se pueden poner restricciones en cuanto al formato y longitud del mismo, pero es requerido. Dos personas no podrán tener un mismo No. de Identidad.
+ **Tipo de documento de identidad (DI)** (*)(Persona): Escoger dentro de los que se han registrado en el sistema. Por defecto mostrar como primera opción `Billete de Identidade` que es el más común.
+ **Nombre de la madre** (*)(Persona)
+ **Nombre del padre** (*)(Persona)
+ **Estado militar** (*)(Persona): `Civil`, `Militar` o `Policía`, escoger uno de estos, el más común es `Civil`.
+ **Situación militar** (*)(Persona): "Receseamento Militar?" Puedo tomar los valores "Sim" o "Não". Cada uno de estos valores posee la codificación 1 y 2 respectivamente. (New)

*Laborales*:
+ **Condición** (*)(Estudiante): escoger entre trabajador o no trabajador, es posible que sea mejor plantearlo en forma de pregunta: ¿es trabajador?
+ **Profesión**:(Estudiante) en caso de que sea trabajador especificar la profesión.
+ **Nombre del trabajo**:(Estudiante) Nombre del trabajo al que pertenece.
+ **Provincia donde su ubica el trabajo**:(Estudiante) Provincia donde se ubica el centro de trabajo. 
+ **Tipo de Institución Laboral**: (Estudiante) (1 dígito) 1 si es pública y 2 si es privada. (New)
+ **Salida con título**: (Estudiante)¿tiene salida con título? En caso positivo escoger entre Bacharelato, Licenciatura o Licenciatura bietápica. Cada una de estas 3 categorías posee un código; los mismos son 1, 2 y 3 respectivamente. (New)


*Datos de contacto*:
+ **Provincia** (*)(Persona): Seleccionar la provincia de residencia de las que están registrados en el sistema.
+ **Municipio** (*)(Persona): Seleccionar el municipio de residencia de los que están registrados en el sistema y pertenezcan a la provincia antes seleccionada.
+ **Comuna** (*)(Persona): Escoger de las que se encuentran registradas para el municipio antes seleccionado.
+ **Dirección** (*)(Persona):
+ **Teléfono** (Persona): Número de teléfono.
+ **Teléfono alternativo** (Persona): Número de teléfono.
+ **e-mail** (Persona): Dirección de correo electrónico.

*Procedencia*:
+ **Habilitación** (Estudiante): nivel alcanzado en el nivel anterior, por ejemplo: 11no, 9no, etc. El valor más común es 12.
+ **Escuela de procedencia** (*)(Estudiante): Escoger de las escuelas de enseñanza media registradas en el sistema.
+ **Tipo de enseñanza media de procedencia** (*)(Estudiante): Escoger el tipo de enseñanza media de procedencia de donde viene el candidato.
+ **Carrera de procedencia** (*)(Estudiante): Nombre de la carrera de la que procede, restringir a 20 caracteres.
+ **Año de conclusión** (*)(Estudiante): Año en que termino carrera de procedencia.
+ **Media final de la Enseñanza Media** (*)(Estudiante): Nota promedio en la enseñanza media. (New)

*Institución*:
+ **Unidad Orgánica** (Estudiante): La unidad orgánica a la que pertenece, dar la posibilidad de escoger de las que estén registradas en la base de datos, cuando se presente el formulario mostrar por defecto la primera que se encuentre en la base de datos.
+ **Forma de acceso** (*)(Estudiante): Se debe escoger entre "EXAME DE INGRESSO", "GRADUADO UNIVERSITARIO", "OUTRA" y "CONCURSO ACADEMICO". Cada una de las anteriores categorías posee la codificación 01, 02, 03 y 04 respectivamente. (New)
+ **Necesita educación especial** (*)(Estudiante): en el caso de de que se marque la necesidad de educación especial se deben seleccionar además las discapacidades del candidato.
+ **Documentos** (Estudiante): `Certificado original` (1), `Cópia de documento` (2), `Documento de trabajo` (3), `Documento Militar` (4), `Internato` (5), escoger 0 o más de estos.
+ **Carrera matriculada** (*)(Estudiante): En caso de que sea un candidato Admitido sería la carrera que se le asignó. En caso de ser un estudiante continúante sería la carrera que ya matriculó en años anteriores. (New)
+ **Modalidad de enseñanza** (*)(Estudiante): Código de la modalidad de de enseñanza, pueden ser "Ensino Presencial", "Semi-presencial" o "A Distancia". Los mismos poseen como código 1,2 y 3 respectivamente. Por defecto estará "Ensino Presencial". (New)
+ **Nivel académico** (*)( Matricula o Confirmación de matricula ): Puede ser uno de los niveles activos en el sistema. Este campo no podrá ser modificado por la persona que matricula, es un dato informativo. Por el momento se establecerá el nivel académico "1º", que es el que matricularán los candidatos admitidos. (New)
+ **Situación académica**(*)(Matricula): Se seleccionará una de las opciones siguientes: "1ª Matrìcula-Novo", "Aprovado em toda-ano anterior", "Aprovado com Cadeiras em atraso", "Repetentes", "Transferencia", "Reprovado", "Licença por Doença", "Continuante bacharelato", "Estagio" y  "Preparação de tessis". Estas opciones poseen el código 1,2,3,4,5,7,9,10,11 y 12 respectivamente. (New)
+ **Estado en la UO**(*)(Estudiante) De acuerdo a los pagos y acciones correspondientes a los procesos de Matrícula y Confirmación de matrícula que haya realizado cada estudiante, se le dará una clasificación. Las mismas pueden ser SIN MATRICULAR CON DEUDA, cuando el estudiante no se ha matriculado o no ha confirmado matrícula y posee deudas, como por ejemplo que no ha pago lo establecido para matricular; SIN MATRICULAR, el estudiante no tiene deuda (por el momento pagó lo establecido para la matrícula o la confirmación) pero no se ha reportado para confirmar sus datos en el sistema y dejar concluida la matrícula o confirmación de matrícula; MATRICULADO CON DEUDAS, el estudiante ha realizado la matrícula o confirmación con éxito pero posee deudas (este aspecto por el momento no lo trabajaremos, lo utilizaremos cuando implementemos el tipo de emolumento "Propina" que es el pago que debe realizar cada estudiante en cada mes del año académico); MATRICULADO, el estudiante ha matriculado o confirmado matrícula con éxito y no tiene deuda alguna.
+ **Internado** (*)(Estudiante): Indicar si el estudiante está internado en una residencia estudiantil. "Internato?". Puede tomar los valores "Sim" o "Não". Estos valores poseen el código 1 y 2 respectivamente. Por defecto estará "Não". (New)
+ **Año en que realizó la primera matrícula en el IES que se está a matricular** (*)(Estudiante): (Instituto de Educación Superior). (New)
+ **Año en que realizó la primera matrícula en la ES**(*)(Estudiante): (Educación Superior). (New)
+ **Bolsa de estudio**: Puede ser "Aproveitamento academico-referencia", "Careccia de recurso do agregado familiar", "Comportamento Exemplar do estudante", "Idade regilamente frequentar o superior", "Bolsa externa", "Bolsa de Credito Interno", "Bolsero de Institucion (funcionario)" o "Sim bolsa". Estas opciones poseen la codificación A, B, C, D, E, G, H y N respectivamente. Por defecto estará en "Sim bolsa". (New)
+ **Número de expediente** (*)(Estudiante): Es el número asignado cuando se inscribió. (Ver en el sistema pues debe ser solo de 4 dígitos y no de 5 como está ahora). En este tengo mis dudas. Lo que propongo es mantener el valor tanto en la tabla Estudiante como en Candidatura, o incluir en la tabla Estudiante un campo que tenga el id de la candidatura, de esa manera se sabrá el Número de expediente.   
+ **Régimen**(*): En caso de ser la primera matrícula debe colocarse el régimen por el cual optó en la matrícula. En caso de ser continúante se debe mantener el régimen que ya en algún momento se había insertado. 
+ **Media de las notas de los exámenes de acceso** (*)(Estudiante): Media obtenida en los exámenes de acceso. Este campo no será modificable. Es un campo que es redundante para los que realizaron los exámenes de acceso en el sistema pero no se puede obviar pues al existir estudiantes de traslado (no se poseen sus notas en los exámenes de acceso) es necesario. (New)
+ **Data de las actualizaciones**(Estudiante): (10 dígitos) Fecha en que realizar anulación de matrícula (baja) o transferencia (alta). (New)
+ **Causa de las actualizaciones**(Estudiante): (10 dígitos) Motivo de interrupción de estudio (baixa) o transferencia (alta). (New)
+ **Número mecanográfico**(Estudiante): Es un número que identificará al estudiante en la universidad. Está compuesto por 12 dígitos. Los dos primeros corresponde al código de registro de la unidad orgánica, asignado por el IES. Los siguientes 2 corresponden al código que el IES le otorga a cada una de sus carreras. Los siguientes 2 corresponden a los 2 últimos dígitos del año en que el estudiante matriculó en el IES. El dígito siguiente estará de acuerdo al sexo del estudiante (1 si es de sexo masculino, 2 si es sexo femenino). Los últimos 5 dígitos serán números consecutivos de los estudiantes pertenecientes a una UO, Carrera y año específico. El sexo no influirá en estos números consecutivos.
+ **Turma**(Estudiante): (10 dígitos) Es el grupo que se le asigna al estudiante, por ejemplo Turma A. (New)    

Nota: Si aparece (Persona) es porque creo debe ir en la tabla Persona y si aparece (Estudiante) es porque creo debe ir en la tabla Estudiante.
