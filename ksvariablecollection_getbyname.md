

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Массив внешних переменных (Интерфейсы ksVariableCollection, IVariableCollection) ](ksvariablecollection.md) > [IVariableCollection - методы ](ksvariablecollection_methods.md) GetByName - Получить указатель на интерфейс элемента массива по имени | Scroll [ [ [ ](ksvariablecollection_getcount.md "К следующему разделу")](ksvariablecollection_methods.md "На уровень выше")](ksvariablecollection_getbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksvariablecollection.md)

Синтаксис Automation:

LPDISPATCH GetByName (BSTR name,

BOOL testFullName,

BOOL testIgnoreCase);

Синтаксис COM:

LPVARIABLE GetByName (LPOLESTR name,

BOOL testFullName,

BOOL testIgnoreCase);

Входные параметры:

| name | \- имя объекта, |
| --- | --- |
| testFullName | \- признак полного имени: TRUE - name - полное имя, FALSE - имя name может быть частью полного имени, |
| testIgnoreCase | \- признак игнорирования регистра символов имени: TRUE - игнорировать регистр, FALSE - учитывать регистр. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс внешней переменной модели [ksVariable](ksvariable.md) или [IVariable](ksvariable.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |