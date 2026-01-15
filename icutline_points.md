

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Интерфейс ICutLine ](icutline.md) > [ICutLine - свойства ](icutline_props.md) Points - Массив координат точек линии разреза/сечения в виде SAFEARRAY double - VT_ARRAY | VT_R8 | Scroll [ [ [ ](icutline_text.md "К следующему разделу")](icutline_props.md "На уровень выше")](icutline_autozone.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutline.md)

Тип данных: VARIANT

Синтаксис Automation:

| Points = Object.Points | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.Points = Points | Установить свойство ([* ](1.md)) |
| Points = Object.GetPoints() | Получить свойство ([**](2.md)) |
| Object.SetPoints( Points ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Points( &Points ) | Получить свойство |
| --- | --- |
| Object.put_Points( Points ) | Установить свойство |
  
Примечание:

Координаты точек располагаются в массиве в следующем порядке:

x0, y0 (начальная точка), x1, y1, ... x2, y2, ... (точки перегибов), xn, yn (конечная точка). Количество элементов массива должно быть четным.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |