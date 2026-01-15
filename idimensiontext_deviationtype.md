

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IDimensionText ](idimensiontext.md) > [IDimensionText - свойства ](idimensiontext_props.md) DeviationType - Тип отклонений | Scroll [ [ [ ](idimensiontext_hastolerance.md "К следующему разделу")](idimensiontext_props.md "На уровень выше")](idimensiontext_deviationon.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimensiontext.md)

Тип данных: Из перечисления [ksDimensionDeviationEnum](ksdimensiondeviationenum.md)

Синтаксис Automation:

| DeviationType = Object.DeviationType | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.DeviationType = DeviationType | Установить свойство ([* ](1.md)) |
| DeviationType = Object.GetDeviationType() | Получить свойство ([**](2.md)) |
| Object.SetDeviationType( DeviationType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DeviationType( &DeviationType ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_DeviationType( DeviationType ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Установите значение свойства равным:

•ksDimDeviation, если требуется внести в размерную надпись предельные отклонения размера,

•ksDimLimits, если требуется внести предельные значения размера (предельные значения записываются одно над другим) или

•ksDimLineLimits, если требуется внести предельные значения размера (предельные значения записываются друг за другом через дефис).

Отклонения или предельные значения размера вычисляются автоматически в соответствии с выбранным квалитетом и номинальным значением размера. При необходимости вы можете ввести значения отклонений или пределов вручную.

Если значения отклонений равны по модулю, но отличаются по знаку, то перед значением отклонения отображается знак ±.

После ввода отклонений или пределов вручную поле Квалитет очищается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |