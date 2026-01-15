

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IDimensionText ](idimensiontext.md) > [IDimensionText - свойства ](idimensiontext_props.md) AutoNominalValue - Автоматическое определение номинального значения размера | Scroll [ [ [ ](idimensiontext_brackets.md "К следующему разделу")](idimensiontext_props.md "На уровень выше")](idimensiontext_accuracydecimalscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimensiontext.md)

Тип данных: BOOL

Синтаксис Automation:

| AutoNominalValue = Object.AutoNominalValue | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.AutoNominalValue = AutoNominalValue | Установить свойство ([* ](1.md)) |
| AutoNominalValue = Object.GetAutoNominalValue() | Получить свойство ([**](2.md)) |
| Object.SetAutoNominalValue( AutoNominalValue ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AutoNominalValue( &AutoNominalValue ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_AutoNominalValue( AutoNominalValue ) | Установить свойство ([* ](1.md)) |
  
Примечание:

По умолчанию признак включен и задает автоматическое вычисление значения размера. Если признак снят, то значение вводили вручную. При необходимости можно вернуть автоматическое вычисление значения размера. Для этого нужно установить флаг в TRUE. При этом отображаемое значение изменится. Точность отображения автоматически вычисленного значения можно задать в диалоге настройки точности размерных надписей.

Если значение размера введено вручную, то настройка точности на него не влияет.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |