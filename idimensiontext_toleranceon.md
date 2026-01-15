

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IDimensionText ](idimensiontext.md) > [IDimensionText - свойства ](idimensiontext_props.md) ToleranceOn - Включить квалитет | Scroll [ [ [ ](idimensiontext_underline.md "К следующему разделу")](idimensiontext_props.md "На уровень выше")](idimensiontext_tolerance.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimensiontext.md)

Тип данных: BOOL

Синтаксис Automation:

| ToleranceOn = Object.ToleranceOn | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.ToleranceOn = ToleranceOn | Установить свойство ([* ](1.md)) |
| ToleranceOn = Object.GetToleranceOn() | Получить свойство ([**](2.md)) |
| Object.SetToleranceOn( ToleranceOn ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ToleranceOn( &ToleranceOn ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_ToleranceOn( ToleranceOn ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Установите свойство в TRUE, чтобы обозначение квалитета было отрисовано в размерной надписи. Значение квалитета может не отображаться, если выбран номер квалитета, для которого отключена вставка в размерную надпись.

Номер, начиная с которого квалитет не вносится в надпись, задается в диалоге настройки точности размерных надписей.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |