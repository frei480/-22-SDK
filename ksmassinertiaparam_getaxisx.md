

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Трехмерное тело ](ca1747705.md) > [МЦХ тела вращения или выдавливания (Интерфейсы ksMassInertiaParam, IMassInertiaParam) ](ksmassinertiaparam.md) > [IMassInertiaParam - методы ](ksmassinertiaparam_methods.md) GetAxisX, GetAxisY, GetAxisZ - Получить вектора направлений главных центральных осей инерции | Scroll [ [ [ ](ksmassinertiaparam_setbitvectorvalue.md "К следующему разделу")](ksmassinertiaparam_methods.md "На уровень выше")](ksmassinertiaparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmassinertiaparam.md)

Синтаксис Automation:

BOOL GetAxisX( double *x, double *y, double *z );

BOOL GetAxisY( double *x, double *y, double *z );

BOOL GetAxisZ( double *x, double *y, double *z );

Синтаксис COM:

BOOL GetAxisX( double *x, double *y, double *z);

BOOL GetAxisY( double *x, double *y, double *z);

BOOL GetAxisZ( double *x, double *y, double *z);

Выходные параметры:

| x, y, z | \- вектор направления. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод применим только для трехмерных объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |