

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Коллекции размеров ](bb2356897.md) > [Интерфейс IDiametralDimensions ](idiametraldimensions.md) > [IDiametralDimensions - свойства ](idiametraldimensions_props.md) DiametralDimension - Диаметральный размер, заданный по индексу | Scroll [ [ [ ](idiametraldimensions_methods.md "К следующему разделу")](idiametraldimensions_props.md "На уровень выше")](idiametraldimensions_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idiametraldimensions.md)

Тип данных: указатель на интерфейс диаметрального размера [IDiametralDimension](idiametraldimension.md)

Синтаксис Automation:

| DiametralDimension = iObject.DiametralDimension( Index ); | Получить свойство([* ](1.md)) |
| --- | --- |
| DiametralDimension = iObject.GetDiametralDimension( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DiametralDimension( Index, &DiametralDimension ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс размера в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс узла. |
| --- | --- |
  
Примечание:

1\. В качестве индекса может использоваться индекс в коллекции и reference объекта.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |