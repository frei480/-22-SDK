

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IIncline ](iincline.md) > [IIncline - свойства ](iincline_propers.md) Faces - Массив уклоняемых граней | Scroll [ [ [ ](iincline_plane.md "К следующему разделу")](iincline_propers.md "На уровень выше")](iincline_direction.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iincline.md)

Тип данных: VARIANT

Синтаксис Automation:

| Faces = Object.Faces | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Faces = Faces | Установить свойство ([* ](1.md)) |
| Faces = Object.GetFaces() | Получить свойство ([**](2.md)) |
| Object.SetFaces( Faces ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Faces( &Faces ) | Получить свойство |
| --- | --- |
| Object.put_Faces( Faces ) | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать грань или массив граней, участвующих в операции уклон.

Массив граней возвращается в виде массива SAFEARRAY граней LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |