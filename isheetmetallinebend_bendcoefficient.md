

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLineBend ](isheetmetallinebend.md) > [ISheetMetalLineBend - свойства ](isheetmetallinebend_props.md) BendCoefficient - Коэффициент нейтрального слоя | Scroll [ [ [ ](isheetmetallinebend_bendleftsidefixed.md "К следующему разделу")](isheetmetallinebend_props.md "На уровень выше")](isheetmetallinebend_angletype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinebend.md)

Тип данных: double

Синтаксис Automation:

| BendCoefficient = iObject.BendCoefficient; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.BendCoefficient = BendCoefficient; | Установить свойство ([* ](1.md)) |
| BendCoefficient = iObject.GetBendCoefficient; | Получить свойство ([**](2.md)) |
| iObject.SetBendCoefficient( BendCoefficient ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BendCoefficient( &BendCoefficient ); | Получить свойство |
| --- | --- |
| iObject->put_BendCoefficient( BendCoefficient ); | Установить свойство |
  
Примечание.

Чтобы свойство было доступно, необходимо установить тип расчета длины развёртки - коэффициент нейтрального слоя. Позволяет считывать и устанавливать коэффициент нейтрального слоя. Get - cвойство будет возвращать коэффициент нейтрального слоя базового листового тела, пока не будет установлен коэффициент нейтрального слоя для сгиба по линии.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |