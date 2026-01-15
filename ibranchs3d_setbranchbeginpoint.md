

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IBranchs3D ](ibranchs3d.md) > [IBranchs3D - методы ](ibranchs3d_methods.md) SetBranchBeginPoint - Установить координаты начала полки или точки привязки | Scroll [ [ [ ](ibranchs3d_setbranchendpoint.md "К следующему разделу")](ibranchs3d_methods.md "На уровень выше")](ibranchs3d_getbranchendpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibranchs3d.md)

Синтаксис Automation:

BOOL SetBranchBeginPoint( double X,

double Y,

double Z );

Синтаксис COM:

HRESULT SetBranchBeginPoint( double X,

double Y,

double Z,

BOOL * Result );

Выходные параметры:

| x, y, z | \- координаты точки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Метод позволяет установить координаты начала полки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |