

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IUnitNumbers ](iunitnumbers.md) > [IUnitNumbers - методы ](iunitnumbers_methods.md) Add - Создать номер узла | Scroll [ [ [ ](imarknodes.md "К следующему разделу")](iunitnumbers_methods.md "На уровень выше")](iunitnumbers_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunitnumbers.md)

Синтаксис Automation:

LPDISPATH Add( );

Синтаксис COM:

HRESULT Add( IUnitNumber** Result);

Возвращаемое значение:

| Result | \- Указатель на интерфейс номера узла [IUnitNumber](iunitnumber.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новый интерфейс номера узла. После получения нового интерфейса нужно задать параметры номера узла и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |