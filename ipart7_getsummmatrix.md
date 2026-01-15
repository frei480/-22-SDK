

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) GetSummMatrix - Получить суммарную матрицу преобразование координат | Scroll [ [ [ ](ipart7_transferobjects.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_transformpoints.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

VARIANT GetSummMatrix( IPart7 * Part1 );

Синтаксис COM:

HRESULT GetSummMatrix( IPart7 * Part1, VARIANT * Result );

Возвращаемое значение:

|  | \- массив SafeArray типа VT_ARRAY | VT_R8. |
| --- | --- |
  
Входные параметры:

| Part1 | \- указатель на интерфейс IPart7 детали из которой нужно сделать пересчет координат. |
| --- | --- |
  
Примечания:

1\. Элементы матрицы возвращаются в виде одномерного массива из шестнадцати элементов.

2\. Матрица имеет размер 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |