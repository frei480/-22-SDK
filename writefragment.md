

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Фрагменты ](frags_fncts.md) WriteFragment - Записать группу во фрагмент | Scroll [ [ [ ](writefragmentw.md "К следующему разделу")](frags_fncts.md "На уровень выше")](localfragmentdefinitionw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](writefragment_example.md)

Аналог данной функции при использовании Automation - метод [ksFragment::ksWriteFragment](ksfragment_kswritefragment.md).

Синтаксис:

int WriteFragment (reference gr,

char *filename,

char *comment,

double xb,

double yb);

Входные параметры:

| gr | \- указатель на группу (0 - записывается группа выделения), |
| --- | --- |
| filename | \- имя файла фрагмента, |
| comment | \- комментарий для фрагмента, |
| xb, yb | \- координаты точки привязки. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [WriteFragmentW](writefragmentw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |