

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IBezier ](ibezier.md) > [IBezier - свойства ](ibezier_props.md) Points - Параметры узлов в виде SAFEARRAY | VT_R8 | Scroll [ [ [ ](ibezier_methods.md "К следующему разделу")](ibezier_props.md "На уровень выше")](ibezier_pointscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ibezier.md)

Тип данных: VARIANT типа VT_ARRAY | VT_R8

Синтаксис Automation:

| Points = Object.Points( AllPoints ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.Points( AllPoints ) = Points | Установить свойство ([* ](1.md)) |
| Points = Object.GetPoints( AllPoints ) | Получить свойство ([**](2.md)) |
| Object.SetPoints( AllPoints, Points ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Points( AllPoints, &Points ) | Получить свойство |
| --- | --- |
| Object.put_Points( AllPoints, Points ) | Установить свойство |
  
Входные параметры:

| BOOL AllPoints | \- TRUE - узел в массиве Points представлен опорной точкой и двумя крайними, \- FALSE - узел в массиве Points представлен только опорной точкой. |
| --- | --- |
  
Примечание:

Свойство позволяет устанавливать и получать параметры узлов кривой.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |