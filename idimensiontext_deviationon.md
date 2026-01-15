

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IDimensionText ](idimensiontext.md) > [IDimensionText - свойства ](idimensiontext_props.md) DeviationOn - Включить отклонения | Scroll [ [ [ ](idimensiontext_deviationtype.md "К следующему разделу")](idimensiontext_props.md "На уровень выше")](idimensiontext_brackets.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimensiontext.md)

Тип данных: BOOL

Синтаксис Automation:

| DeviationOn = Object.DeviationOn | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.DeviationOn = DeviationOn | Установить свойство ([* ](1.md)) |
| DeviationOn = Object.GetDeviationOn() | Получить свойство ([**](2.md)) |
| Object.SetDeviationOn( DeviationOn ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DeviationOn( &DeviationOn ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_DeviationOn( DeviationOn ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Установите свойство в TRUE, чтобы отклонения или пределы были отрисованы в размерной надписи. Если пределы включены в размерную надпись, а квалитет нет, то номинальное значение в размерной надписи не отображается.

Если отображение предельных значений размера включено, а квалитет не задан, то изменение геометрии размера (например, при перестроении ассоциативного размера) не приводит к пересчету предельных значений.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |