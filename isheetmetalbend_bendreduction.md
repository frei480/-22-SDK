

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalBend ](isheetmetalbend.md) > [ISheetMetalBend - свойства ](isheetmetalbend_props.md) BendReduction - Уменьшение сгиба | Scroll [ [ [ ](isheetmetalbend_bendrelease.md "К следующему разделу")](isheetmetalbend_props.md "На уровень выше")](isheetmetalbend_bendobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalbend.md)

Тип данных: double

Синтаксис Automation:

| BendReduction = iObject.BendReduction(); | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.BendReduction() = BendReduction; | Установить свойство ([* ](1.md)) |
| BendReduction = iObject.GetBendReduction(); | Получить свойство ([**](2.md)) |
| iObject.SetBendReduction( BendReduction ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BendReduction( &BendReduction ); | Получить свойство |
| --- | --- |
| iObject->put_BendReduction( BendReduction ); | Установить свойство |
  
Примечание.

Чтобы свойство было доступно, необходимо установить тип расчета длины развёртки - уменьшение сгиба. Позволяет считывать и устанавливать уменьшение сгиба. Get - cвойство будет возвращать уменьшение сгиба базового листового тела пока не будет установлено "уменьшение сгиба" для сгиба.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |