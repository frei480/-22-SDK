

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Интерфейс макроэлемента (ksMacro3DDefinition, IMacro3DDefinition) ](ksmacro3ddefinition.md) > [IMacro3DDefinition - методы ](ksmacro3ddefinition_methods.md) SetUserParam - Установить параметры пользователя | Scroll [ [ [ ](ksunioncomponentsdefinition.md "К следующему разделу")](ksmacro3ddefinition_methods.md "На уровень выше")](ksmacro3ddefinition_setobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmacro3ddefinition.md)

Синтаксис Automation:

BOOL SetUserParam (LPDISPATCH userPars);

Входные параметры:

| userPars | \- указатель на интерфейс пользовательских параметров [ksUserParam](ksuserparam.md). |
| --- | --- |
  
Синтаксис COM:

BOOL SetUserParam (void *value,

unsigned int size,

LPOLESTR nameFile,

LPOLESTR nameLib,

int number );

Входные параметры:

| value | \- указатель на пользовательскую структуру параметров, |
| --- | --- |
| size | \- размер структуры параметров, |
| nameFile | \- имя файла прикладной библиотеки для последующего редактирования через библиотеку (0 - запоминается текущая библиотека), |
| nameLib | \- имя прикладной библиотеки для последующего редактирования через библиотеку (0 - запоминается текущая библиотека), |
| number | \- номер команды в прикладной библиотеке для последующего редактирования через библиотеку (-1 - запоминается текущая команда). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

Данный метод позволяет сохранить параметры пользователя для последующего редактирования с помощью библиотеки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |