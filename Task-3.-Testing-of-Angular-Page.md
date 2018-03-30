ссылка на документ - https://goo.gl/Lt29gE

|No. Test Suite|	Test Suite	|No. Test Case|	Test Case Summary|	Test Case Description	| Expected Results |	Test Comments	|Date	|Result	|Tester Name|
| :---:         | :---         |:---:         |     :---      |          :--- | :---         | :---         |:---:         |     :---      |          :--- |
|2|	Проверка Top-навигации|||||||||
|2.1|	отображение топ-навигатии|	1|	открыть страницу (Test Suite 1)|	|	страница https://angular.io/docs открыта|
|||2|	проверить отображение топ-навигации|1)проверить отображение топ-навигации 2)проверить отображение отдельных блоков топ-навигации|на странице имеется топ-навигация. топ-навигация разбита на 4 блока: 1)кнопка меню 2)логотип Angular 3)топ-меню 4)строка поиска|
|2.2|проверка кнопки меню|1|открыть страницу (Test Suite 1)|	|страница https://angular.io/docs открыта|
|||2|проверить отображение кнопки меню|	|в левом верхнем углу отображается кнопка меню ("hamburger mat-button")|
|||3|проверить закрытие left-меню| |- кликнуть по кнопке меню|left-меню закрыто и не отображается на странице|
|||4|проверить открытие left-меню|	|- кликнуть по кнопке меню|	left-меню снова отображается на странице|
|2.3|проверка логотипа|1|открыть страницу (Test Suite 1)|	|страница https://angular.io/docs открыта|
|||2|проверить отображение логотипа Angular|	|в топ-навигации после кнопки меню отображается логотип Angular|
|||3|проверить ссылку на домашнюю страницу|- кликнуть по логотипу Angular|редирект на https://angular.io/|
|2.4|проверка топ-меню|1|открыть страницу (Test Suite 1)|	|страница https://angular.io/docs открыта|
|||2|проверить отображение топ-меню||в топ-навигации после логотипа Angular отображается топ-меню со следующими пунктами:- FEATURES - DOCS - RESOURCES - EVENTS - BLOG|
|||3|проверить ссылку FEATURES|- навести курсор на пункт FEATURES - кликнуть по пункту FEATURES|- при наведении курсора текст меняет цвет с белого на голубой - после клика срабатывает редирект на https://angular.io/features"|
|||4|проверить ссылку DOCS|- навести курсор на пункт DOCS - кликнуть по пункту DOCS|- при наведении курсора текст меняет цвет с белого на голубой - после клика редирект не срабатывает и страница не обновляется|
|||5|проверить ссылку RESOURCES|- навести курсор на пункт RESOURCES - кликнуть по пункту RESOURCES|- при наведении курсора текст меняет цвет с белого на голубой - после клика срабатывает редирект на https://angular.io/resources|
|||6|проверить ссылку EVENTS|- навести курсор на пункт EVENTS - кликнуть по пункту EVENTS|- при наведении курсора текст меняет цвет с белого на голубой - после клика срабатывает редирект на https://angular.io/events|
|||7|проверить ссылку BLOG|- навести курсор на пункт BLOG - кликнуть по пункту BLOG|- при наведении курсора текст меняет цвет с белого на голубой - после клика срабатывает редирект на https://blog.angular.io/|
|2.5|проверка строки поиска|1|открыть страницу (Test Suite 1)||страница https://angular.io/docs открыта|
|||2|проверить отображение строки поиска||в правом верхнем углу страницы в топ-навигации отображается строка поска, представляющая собой инпут с лэйблом "Search"|
|2.5.1|нет результатов|1|проверить поиск отсутствующей на сайте информации|- кликнуть по инпуту - ввести текст, который отсутствует на сайте|- инпут удлиняется при клике - текст введён - в инпуте отображается крестик - под топ-навигацией отображается поле результатов поиска с текстом "No results found."
|||2|проверить очистку инпута|- кликнуть на крестик|- инпут очищен - поле результатов поиска не отображается"|
||есть результаты|1|проверить поиск имеющейся на сайте информации|- кликнуть по инпуту - ввести текст, который имеется на сайте|- инпут удлиняется при клике - текст введён - в инпуте отображается крестик - под топ-навигацией отображается поле результатов поиска с результатами - результаты разделены на подгруппы API, GUIDE, OTHER, TUTORIAL - в скобках после каждого заголовка подгруппы указано количество упоминаний введённой в строку поиска комбинации
|||2|проверить ссылки результатов поиска|кликнуть по пункту в списке результатов|каждый пункт в списке результатов является ссылкой на место упоминания слова из поисковой строки. При клике по пункту срабатывает переход на страницу с упоминанием.|
|3|Проверка Left-навигации|
|3.1|проверка пунктов left-меню|1|открыть left-меню|- кликнуть по кнопке меню|left-меню снова отображается на странице|
|||2|проверить пункты left-навигации||1) в left-навигации содержатся следующие пункты:- GETTING STARTED - TUTORIAL - FUNDAMENTALS - TECHNIQUES - API 2) пункты TUTORIAL, FUNDAMENTALS и TECHNIQUES содержат подпункты|
|||3|проверить пункт меню TUTORIAL|- кликнуть по пункту меню TUTORIAL|- пункт развернут и отобразились следующие подпункты: 1. Introduction 2. The Application Shell 3. The Hero Editor 4. Displaying a List 5. Master/Detail Components 6. Services 7. Routing 8. HTTP"
|||4|проверить пункт меню TECHNIQUES|- кликнуть по пункту меню TECHNIQUES|- пункт развернут и отобразились следующие подпункты: -Architecture -Components & Templates -Forms -Observables & RxJS -Bootstrapping -NgModules -Dependency Injection -HttpClient -Routing & Navigation -Testing -Cheat Sheet|
|||5|проверить пункт меню FUNDAMENTALS|- кликнуть по пункту меню FUNDAMENTALS|- пункт развернут и отобразились следующие подпункты: -Internationalization (i18n) -Language Service -Security -Setup & Deployment -Service Workers -Upgrading -Server-side Rendering -Visual Studio 2015 QuickStart -Style Guide -Glossary"|
|3.2|проверка переходов|1|проверить пункт меню GETTING STARTED|- кликнуть по пункту меню GETTING STARTED|- переход на https://angular.io/guide/quickstart|
|||2|проверить пункт меню Introduction|- кликнуть по пункту меню Introduction|- переход на https://angular.io/tutorial|
|||3|проверить пункт меню The Application Shell|- кликнуть по пункту меню The Application Shell|- переход на https://angular.io/tutorial/toh-pt0|
|||4|проверить пункт меню The Hero Editor|- кликнуть по пункту меню GETTING STARTED|- переход на https://angular.io/tutorial/toh-pt1|
|3.3|проверка кнопки версии|1|проверить отображение кнопки версии||под пунктами меню отображается номер версии "stable (v5.2.9)"|
|||2|выбрать версию|кликнуть кнопку версии|"выводятся следующие варианты: -next -stable (v5.2.9) -v4 (LTS) -v2 -AngularDart|
|||3|next|выбрать next|переход на https://next.angular.io/|
|||4|v4 (LTS)|- вернуться на angular.io/docs - выбрать v4 (LTS)|переход на https://v4.angular.io/docs|
|||5|v2|- вернуться на angular.io/docs - выбрать v2|переход на https://v2.angular.io/docs/ts/latest/|
|||6|AngularDart|- вернуться на angular.io/docs - выбрать AngularDart|переход на https://webdev.dartlang.org/angular|
|4|Проверка текстов на странице|1|проверить текст||на странице выводится: - баннер ""This is the archived documentation for Angular v4. Please visit angular.io to see documentation for the current version of Angular."", где <a href=""https://angular.io/"">angular.io</a> - заголовок ""What is Angular?"" - горизонтальная черта - текст ""Angular is a platform that makes it easy to build applications with the web. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. Angular empowers developers to build applications that live on the web, mobile, or the desktop"" - контейнер с 3-мя карточками - заголовок "Assumptions"" - текст ""This documentation assumes that you are already familiar with JavaScript, and some of the tools from the latest standards such as classes and modules. The code samples are written using TypeScript. Most Angular code can be written with just the latest JavaScript, using types for dependency injection, and using decorators for metadata."", где ""JavaScript"", ""latest standards"", ""classes"", ""modules"", ""TypeScript"", ""types"" и ""decorators"" являются ссылками. - заголовок ""Feedback"" - и текст ""You can sit with us! You can file documentation issues and create pull requests on the Angular Github repository. The contributing guide will help you contribute to the community. Our community values respectful, supportive communication. Please consult and adhere to the code of conduct."", где ""issues"", ""pull requests"", ""contributing guide"" и ""code of conduct"" являются ссылками."|
|||2|проверить ссылки в тексте||""angular.io"" -> https://angular.io/; ""JavaScript"" -> https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript; ""latest standards"" -> https://babeljs.io/learn-es2015/, 
""classes"" -> https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes, 
""modules"" -> https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import, 
""TypeScript"" -> https://www.typescriptlang.org/, 
""types"" -> https://www.typescriptlang.org/docs/handbook/classes.html, 
""decorators"" -> https://www.typescriptlang.org/docs/handbook/decorators.html,
""issues"" -> https://github.com/angular/angular/issues, 
""pull requests"" -> https://github.com/angular/angular/pulls, 
""contributing guide"" -> https://github.com/angular/angular/blob/master/CONTRIBUTING.md, 
""code of conduct"" -> https://github.com/angular/code-of-conduct/blob/master/CODE_OF_CONDUCT.md."