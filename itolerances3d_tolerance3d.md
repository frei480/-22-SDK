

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс ITolerances3D ](itolerances3d.md) > [ITolerances3D - свойства ](itolerances3d_props.md) Tolerance3D - Указатель на допуск формы 3D, заданный по индексу | Scroll [ [ [ ](itolerances3d_methods.md "К следующему разделу")](itolerances3d_props.md "На уровень выше")](itolerances3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itolerances3d.md)

Тип данных: указатель на интерфейс [ITolerance](itolerance.md)

Синтаксис Automation:

| Tolerance = iObject.Tolerance( Index ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| Tolerance = iObject.GetTolerance( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Tolerance( Index, &Tolerance ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- VT_BSTR - имя объекта, VT_I4 - индекс объекта. |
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