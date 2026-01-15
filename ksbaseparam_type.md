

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Обозначение базы (Интерфейс ksBaseParam) ](ksbaseparam.md) > [ksBaseParam - свойства ](ksbaseparam_props.md) type - Способ задания надписи в обозначении базы | Scroll [ [ [ ](ksbaseparam_x1.md "К следующему разделу")](ksbaseparam_props.md "На уровень выше")](ksbaseparam_style.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksbaseparam.md)

Тип данных: BOOL

Значения свойства:

| FALSE | \- текст в виде строки (текст определяется свойством [ksBaseParam::str](ksbaseparam_str.md)), |
| --- | --- |
| TRUE | \- динамический массив компонент текстов (текст определяется массивом pTextItem (смотрите методы [ksBaseParam::GetPTextItem](ksbaseparam_getptextitem.md) и [ksBaseParam::SetPTextItem](ksbaseparam_setptextitem.md)). |
  
Синтаксис Automation:

| type = iBaseParam.type | Получить свойство ([* ](1.md)) |
| --- | --- |
| iBaseParam.type = type | Установить свойство ([* ](1.md)) |
| type = iBaseParam.GetType() | Получить свойство ([**](2.md)) |
| iBaseParam.SetType( type ) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |