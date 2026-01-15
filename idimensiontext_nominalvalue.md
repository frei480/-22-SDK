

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IDimensionText ](idimensiontext.md) > [IDimensionText - свойства ](idimensiontext_props.md) NominalValue - Значение размера | Scroll [ [ [ ](idimensiontext_prefix.md "К следующему разделу")](idimensiontext_props.md "На уровень выше")](idimensiontext_nominaltext.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimensiontext.md)

Тип данных: double

Синтаксис Automation:

| NominalValue = Object.NominalValue | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.NominalValue = NominalValue | Установить свойство ([* ](1.md)) |
| NominalValue = Object.GetNominalValue() | Получить свойство ([**](2.md)) |
| Object.SetNominalValue( NominalValue ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_NominalValue( &NominalValue ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_NominalValue( NominalValue ) | Установить свойство ([* ](1.md)) |
  
Примечание:

1\. Позволяет получить и установить значение размера.

2\. При изменении свойства выполняются следующие действия:

•формируется текстовое значение номинала [IDimensionText::NominalText](idimensiontext_nominaltext.md);

•у размера снимается признак автоматического определения номинального значения [IDimensionText::AutoNominalValue](idimensiontext_autonominalvalue.md);

Значение размера при этом не изменяется. Значение размера изменяется при изменении параметров размера, например, при изменении расстояния между выносными линиями линейного размера.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |