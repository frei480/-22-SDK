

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IDrawingObject1 ](idrawingobject1.md) > [IDrawingObject1 - методы ](idrawingobject1_methods.md) GetHyperLinkParam - Получить параметры гиперссылки | Scroll [ [ [ ](idrawingobject1_newconstraint.md "К следующему разделу")](idrawingobject1_methods.md "На уровень выше")](idrawingobject1_getcurve2d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingobject1.md)

Синтаксис Automation:

BSTR GetHyperLinkParam( ksHyperLinkTypeEnum * Type,

IDrawingObject ** LinkObject,

long * Level );

Синтаксис COM:

HRESULT GetHyperLinkParam( ksHyperLinkTypeEnum * Type,

IDrawingObject ** LinkObject,

long * Level,

BSTR * Result );

Возвращаемое значение:

текст гиперссылки.  
---  
  
Возвращаемое значение:

| Type | \- тип ссылки, |
| --- | --- |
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