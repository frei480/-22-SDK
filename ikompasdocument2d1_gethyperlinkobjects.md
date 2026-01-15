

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) GetHyperLinkObjects - Получить объекты, имеющие гиперссылку | Scroll [ [ [ ](ikompasdocument2d1_getobjectbyid.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_destroyobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

VARIANT GetHyperLinkObjects( ksHyperLinkTypeEnum Type,

IDrawingObject * LinkObject,

long Level,

BSTR Text );

Синтаксис COM:

HRESULT GetHyperLinkObjects( ksHyperLinkTypeEnum Type,

IDrawingObject * LinkObject,

long Level,

BSTR Text,

VARIANT * Result );

Возвращаемое значение:

VT_DISPATCH или массив VT_ARRAY | VT_DISPATCH объектов, содержащих ссылку

Входные параметры:

| Type | \- тип ссылки, |
| --- | --- |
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