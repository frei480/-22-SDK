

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Feature - методы ](ksfeature_methods.md) VariableCollectionEx - Получить массив переменных из источника | Scroll [ [ [ ](ksfeaturecollection.md "К следующему разделу")](ksfeature_methods.md "На уровень выше")](ksfeature_variablecollection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfeature.md)

Синтаксис Automation:

LPDISPATCH VariableCollectionEx( BOOL sourсe );

Синтаксис COM:

LPVARIABLECOLLECTION VariableCollectionEx( BOOL sourсe );

Входные параметры:

| Sourсe | \- признак получения списка переменных и значений из источника. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс коллекции переменных [ksVariableCollection](ksvariablecollection.md)[ или ](ksvariablecollection.md)[IvariableCollection](ksvariablecollection.md). |
| --- | --- |
  
Примечание:

Метод позволяет получать и изменять переменные в исходном документе детали без открытия документа в отдельном окне или вслепую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |