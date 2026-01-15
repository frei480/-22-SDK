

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IPaintObject ](ipaintobject.md) > [IPaintObject - методы ](ipaintobject_methods.md) GetTransformMatrix - Получить коэффициенты для матрицы преобразования координат | Scroll [ [ [ ](ba1711159.md "К следующему разделу")](ipaintobject_methods.md "На уровень выше")](ipaintobject_gethwnd.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipaintobject.md)

Синтаксис Automation:

void GetTransformMatrix (double* a11,

double* a12,

double* a13,

double* a14,

double* a21,

double* a22,

double* a23,

double* a24);

Синтаксис COM:

HRESULT GetTransformMatrix ([out]double* a11,

[out]double* a12,

[out]double* a13,

[out]double* a14,

[out]double* a21,

[out]double* a22,

[out]double* a23,

[out]double* a24);

Выходные параметры:

| a11, a12, a13, a14, a21, a22, a23, a24 | \- коэффициенты для матрицы преобразования координат. |
| --- | --- |
  
Примечание:

Матрица для преобразования координат mm -> LP:

Xlp = Xmm * a11 + Ymm * a12 + Zmm * a13 + a14;

Ylp = Xmm * a21 + Ymm * a22 + Zmm * a23 + a24;

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |