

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Положение объекта (Интерфейсы ksPlacement, IPlacement) ](ksplacement.md) > [IPlacement - методы ](ksplacement_methods.md) InitByMatrix3D - Установить систему координат по матрице | Scroll [ [ [ ](ksplacement_pointprojection.md "К следующему разделу")](ksplacement_methods.md "На уровень выше")](ksplacement_getvector.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplacement.md)

Синтаксис Automation:

BOOL InitByMatrix3D( VARIANT * mtr );

Синтаксис COM:

BOOL InitByMatrix3D( VARIANT * mtr );

Входные параметры:

| mtr | \- массив SafeAttray типа (VT_ARRAY | VT_R8). |
| --- | --- |
  
Примечание:

1\. Элементы матрицы возвращаются в виде одномерного массива из 16 элементов.

2\. Матрица имеет размер 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |