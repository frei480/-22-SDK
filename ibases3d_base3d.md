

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IBases3D ](ibases3d.md) > [IBases3D - свойства ](ibases3d_props.md) Base3D - Обозначение базы, заданное по индексу | Scroll [ [ [ ](ibases3d_methods.md "К следующему разделу")](ibases3d_props.md "На уровень выше")](ibases3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibases3d.md)

Тип данных: указатель на интерфейс [IBase3D](ibase3d.md)

Синтаксис Automation:

| Base3D = iObject.Base3D( Index ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| Base3D = iObject.GetBase3D( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Base3D( Index, &Base3D ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | VT_BSTR - имя объекта, VT_I4 - индекс объекта. |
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