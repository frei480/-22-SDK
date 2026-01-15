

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления касаний и сопряжений ](tan_couple_fncts_common.md) ksCouplingCircleCircle - Получить параметры сопрягающих окружностей определенного радиуса и точки сопряжения для двух окружностей | Scroll [ [ [ ](kscouplinglinecircle.md "К следующему разделу")](tan_couple_fncts_common.md "На уровень выше")](couplinglineline.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscouplingcirclecircle_exampls.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksCouplingCircleCircle.](ksmathematic2d_kscouplingcirclecircle.md)

Синтаксис:

void ksCouplingCircleCircle (double xc1,

double yc1,

double radc1,

double xc2,

double yc2,

double radc2,

double rad,

int *kp,

CON *con);

Входные параметры:

| xc1, yc1 | \- координаты центра первой окружности, |
| --- | --- |
| radc1 | \- радиус первой окружности, |
| xc2, yc2 | \- координаты центра второй окружности, |
| radc2 | \- радиус второй окружности, |
| rad | \- радиус окружности сопряжения. |
  
Выходные параметры:

| kp | -количество сопрягающих окружностей, |
| --- | --- |
| con | [Структура параметров сопрягающей окружности...](structcon.md) (описана в LTDEFINE.H). |
  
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