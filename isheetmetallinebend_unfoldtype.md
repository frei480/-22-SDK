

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLineBend ](isheetmetallinebend.md) > [ISheetMetalLineBend - свойства ](isheetmetallinebend_props.md) UnfoldType - Способ определения длины развертки | Scroll [ [ [ ](isheetmetalribs.md "К следующему разделу")](isheetmetallinebend_props.md "На уровень выше")](isheetmetallinebend_straighten.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinebend.md)

Тип данных: из перечисления [ksUnfoldTypeEnum](ksunfoldtypeenum.md)

Синтаксис Automation:

| UnfoldType = iObject.UnfoldType; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.UnfoldType = UnfoldType; | Установить свойство ([* ](1.md)) |
| UnfoldType = iObject.GetUnfoldType; | Получить свойство ([**](2.md)) |
| iObject.SetUnfoldType( UnfoldType ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UnfoldType( &UnfoldType ); | Получить свойство |
| --- | --- |
| iObject->put_UnfoldType( UnfoldType ); | Установить свойство |
  
Примечание.

Позволяет считывать и устанавливать способ определения длины развертки. Если задан способ определения длины развертки - из таблицы, то будут недоступны свойства установки (Set) для коэффициента нейтрального слоя, величины сгиба и уменьшения сгиба, т.к они будут браться из таблицы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |