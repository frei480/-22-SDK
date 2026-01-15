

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Массив внешних переменных (Интерфейсы ksVariableCollection, IVariableCollection) ](ksvariablecollection.md) > [IVariableCollection - методы ](ksvariablecollection_methods.md) RemoveVariable - Удалить переменную | Scroll [ [ [ ](ksvariable.md "К следующему разделу")](ksvariablecollection_methods.md "На уровень выше")](ksvariablecollection_refresh.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksvariablecollection.md)

Синтаксис Automation:

BOOL RemoveVariable (BSTR name);

Синтаксис COM:

BOOL RemoveVariable (LPOLESTR name);

Входные параметры:

| name | \- имя переменной. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

1\. Переменную можно удалить только для [ksFeature](ksfeature.md) и [IFeature](ksfeature.md).

2\. Массив автоматически обновляется в случае удачного завершения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |