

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс ITolerances ](itolerances.md) > [ITolerances - свойства ](itolerances_props.md) Tolerance - Указатель на допуск формы, заданныйпо индексу | Scroll [ [ [ ](itolerances_methods.md "К следующему разделу")](itolerances_props.md "На уровень выше")](itolerances_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itolerances.md)

Тип данных: указатель на интерфейс [ITolerance](itolerance.md)

Синтаксис Automation:

| Tolerance = iObject.Tolerance( Index ); | Получить свойство([* ](1.md)) |
| --- | --- |
| Tolerance = iObject.GetTolerance( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Tolerance( Index, &Tolerance ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | VT_I4 - индекс объекта. |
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