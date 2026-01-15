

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления касаний и сопряжений ](tan_couple_fncts_common.md) ksCouplingLineCircle - Получить параметры сопрягающих окружностей определенного радиуса и точки касания при сопряжении окружности и прямой | Scroll [ [ [ ](kscouplinglineline.md "К следующему разделу")](tan_couple_fncts_common.md "На уровень выше")](kscouplingcirclecircle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscouplinglinecircle_example.md)

Аналог данной функции при использовании Automation - метод [Mathematic2D::ksCouplingLineCircle](ksmathematic2d_kscouplinglinecircle.md).

Синтаксис:

void ksCouplingLineCircle (double xc,

double yc,

double radc,

double x1,

double y1,

double angle1,

double rad,

int *kp,

CON *con);

Входные параметры:

| xc, yc | \- координаты центра окружности, |
| --- | --- |
| radc | \- радиус окружности, |
| x1, y1 | \- координаты точки на прямой, |
| angle1 | \- угол наклона прямой. |
  
Выходные параметры:

| rad | \- радиус окружности сопряжения, |
| --- | --- |
| kp | -количество сопрягающих окружностей, |
| con | \- [Структура параметров сопрягающей окружности...](structcon.md) (описана в LTDEFINE.H). |
  
Примечание:

Заполняются до 8 структур CON, если сопряжение существует.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |