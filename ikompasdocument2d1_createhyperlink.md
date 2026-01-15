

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) CreateHyperLink - Создать гиперссылку | Scroll [ [ [ ](ikompasdocument2d1_deletehyperlinks.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_copyobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

BOOL CreateHyperLink( VARIANT Objects,

ksHyperLinkTypeEnum Type,

BSTR Text,

IDrawingObject * LinkObject,

longLevel );

Синтаксис COM:

HRESULT CreateHyperLink( VARIANT Objects,

ksHyperLinkTypeEnum Type,

BSTR Text,

IDrawingObject * LinkObject,

long Level,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Objects | \- VT_DISPATCH или массив VT_ARRAY | VT_DISPATCH объектов, содержащих ссылку, |
| --- | --- |
| Type | \- тип ссылки, |
| Text | \- текст ссылки, |
| LinkObject | \- объект, на который сделана ссылка, |
| Level | \- уровень. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |