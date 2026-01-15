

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IGabaritObject ](igabaritobject.md) > [IGabaritObject - методы ](igabaritobject_methods.md) GetCurrentGabarit - Получить текущий габарит документа | Scroll [ [ [ ](igabaritobject_getgabaritmodifying.md "К следующему разделу")](igabaritobject_methods.md "На уровень выше")](igabaritobject_addgabarit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](igabaritobject.md)

Синтаксис Automation:

void GetCurrentGabarit (long nPage,

double* p1X,

double* p1Y,

double* p1Z,

double* p2X,

double* p2Y,

double* p2Z);

Синтаксис COM:

HRESULT GetCurrentGabarit ([in]long nPage,

[out]double *p1X,

[out]double *p1Y,

[out]double *p1Z,

[out]double *p2X,

[out]double *p2Y,

[out]double *p2Z )

Входные параметры:

| nPage | \- номер листа, начиная с единицы. |
| --- | --- |
  
Выходные параметры:

| p1X, p1Y, p1Z, p2X, p2Y, p2Z | \- координаты габаритной рамки документа. |
| --- | --- |
  
Примечание:

Метод позволяет получить текущий габарит документа в миллиметрах. Для многолистовых документов можно получить габарит конкретного листа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |