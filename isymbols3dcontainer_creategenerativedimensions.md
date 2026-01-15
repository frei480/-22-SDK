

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Контейнер ](bc2273864.md) > [Интерфейс ISymbols3DContainer ](isymbols3dcontainer.md) > [ISymbols3DContainer - методы ](isymbols3dcontainer_methods.md) CreateGenerativeDimensions - Отобразить размеры эскизов и операций | Scroll [ [ [ ](isymbols3dcontainer_getdimensionvariable.md "К следующему разделу")](isymbols3dcontainer_methods.md "На уровень выше")](isymbols3dcontainer_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isymbols3dcontainer.md)

Синтаксис Automation:

BOOL CreateGenerativeDimensions( VARIANT Objects, BOOL CreateZeroDimensions );

Синтаксис COM:

HRESULT CreateGenerativeDimensions( VARIANT Objects, BOOL CreateZeroDimensions , BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Objects | \- объект или массив объектов ( VT_DISPATCH или VT_ARRAY | VT_DISPATCH), для которых нужно отобразить размеры, |
| --- | --- |
| CreateZeroDimensions | \- создавать размеры с нулевым значением. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |