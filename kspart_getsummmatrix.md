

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetSummMatrix - Получить суммарную матрицу преобразования координат | Scroll [ [ [ ](ksuserparam_libname_example.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

VARIANT GetSummMatrix( LPDISPATCH part1 );

Синтаксис COM:

BOOL GetSummMatrix( VARIANT * matrix,

LPPART part1 );

Входные параметры:

| part1 | \- указатель на интерфейс [ksPart](kspart.md) или [IPart](kspart.md) детали из которой нужно сделать пересчет координат. |
| --- | --- |
  
Возвращаемое значение:

| массив SafeArray типа VT_ARRAY | VT_R8 |  |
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