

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IParts7 ](iparts7.md) > [IParts7 - методы ](iparts7_methods.md) MoveParts - Переместить вставки | Scroll [ [ [ ](iparts7_saveasdetail.md "К следующему разделу")](iparts7_methods.md "На уровень выше")](iparts7_findpart.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparts7.md)

Синтаксис Automation:

BOOL MoveParts( VARIANT Parts );

Синтаксис COM:

HRESULT MoveParts( VARIANT Parts, BOOL * Result );

Возвращаемое значение:

| TRUE | \- есть локальный результат, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Parts | \- Список SafeArray VT_ARRAY | VT_DISPATCH перемещаемых вставок [IPart7](ipart7.md). |
| --- | --- |
  
Примечание

Функция позволяет переместить вставки по дереву сборки. Например, можно переместить вставки одной подсборки в другую подсборку или в верхнюю сборку.

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |