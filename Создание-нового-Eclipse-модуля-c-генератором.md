## Информация
Новые генераторы для ядра языка poST в Eclipse IDE реализуются как отдельные модули и автоматически загружаются ядром.  
Нет необходимости редактировать исходный код ядра. Только реализуйте новый модуль со всеми зависимостями.  
Исходный код модуля хранится в Eclipse Workspace, отдельно от исходного кода ядра языка poST. Таким образом, вы можете использовать GIT в Eclipse Workspace для сохранения только исходного кода модуля, без кода ядра.


Новые модули реализуются с помощью языка программирования [Xtend](https://www.eclipse.org/xtend/) и фреймворка [Xtext](https://www.eclipse.org/Xtext/).

## Создание проекта Eclipse модуля c генератором
1. Создать новый пустой Eclipse Workspace
2. Импортировать / Обновить проект ядра языка poST (смотрите [Импорт и обновление проекта ядра языка poST в Eclipse IDE с удаленного репозитория](https://github.com/v-bashev/post_core/wiki/Импорт-и-обновление-проекта-ядра-языка-poST-в-Eclipse-IDE-с-удаленного-репозитория))
3. Открыть: "File" -> "New" -> "Project..." -> "Plug-in Development" -> "Plug-in Project"
4. Ввести "Project name" (Рекомендация: начать с `su.nsk.iae.post.<имя вашего пакета>`)
5. Нажать "Next"
6. Ввести "Version", "Name", "Vendor" (Для примера `Institute of Automation and Electrometry SB RAS`)
7. В "Execution Environment" выберите `JavaSE-11`
8. Убрать все галочки в "Options"
9. Нажать "Finish"
10. Нажать правой кнопкой на созданный проект -> "New":  
    10.1. Создать новую папку с именем `xtend-gen`  
    10.2. Создать новый файл с именем `plugin.xml` (Если он не был создан автоматически)
11. Создать новый пакет в папке `src` (Рекомендация: начать с `su.nsk.iae.post.<your package name>`)
12. Создать новый Xtend Class (в данном пункте пустой) в созданном пакете, этот файл будет точкой старта генератора 
13. Открыть "META-INF" -> `MANIFEST.MF` файл с исходным кодом:  
    13.1. Найти строчку с `Bundle-SymbolicName: su.nsk.iae.post.generator.<имя вашего пакета>` и добавить `; singleton:=true`. Чтобы она выглядела так:
	```MF
	Bundle-SymbolicName: su.nsk.iae.post.generator.<имя вашего пакета>; singleton:=true
	```
    13.2. Добавьте следующие строки в конец файла:
	```MF
	Export-Package: su.nsk.iae.post.generator.<имя вашего пакета>
	Bundle-ActivationPolicy: lazy
	Require-Bundle: org.eclipse.xtext,
	 org.eclipse.xtext.xbase,
	 su.nsk.iae.post
	```
14. Унаследовать файл из пункта 12. от `IPoSTGenerator`. Это ваша Начальная точка. Реализовать 4 метода:  
    12.1. `override setModel(Model model)` — обработка входной Model языка (Для примера: извлечение всех программ, ФБ и конфигурации)  
    12.2. `override beforeGenerate(Resource input, IFileSystemAccess2 fsa, IGeneratorContext context)` — подготовка перед генерацией  
    12.3. `override doGenerate(Resource input, IFileSystemAccess2 fsa, IGeneratorContext context)` — генерация  
    12.4. `override afterGenerate(Resource input, IFileSystemAccess2 fsa, IGeneratorContext context)` — освобождение ресурсов после генерации
15. Открыть `plugin.xml` файл с исходным кодом и ввести:
	```XML
	<plugin>
		<extension
			name="<Имя вашего модуля>"
			point="su.nsk.iae.post.post_extension">
			<client
				class="<Путь до Xtend Class (Начальной точки)"></client>
		</extension>
	</plugin>
	```
16. Готово