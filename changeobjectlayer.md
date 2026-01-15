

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа со слоями ](cm1740643.md) > [Функции работы со слоями ](layers_fncts_common.md) ChangeObjectLayer - Изменить слой объекта | Scroll [ [ [ ](getlayernumber.md "К следующему разделу")](layers_fncts_common.md "На уровень выше")](layers_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](changeobjectlayer_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksChangeObjectLayer](ksdocument2d_kschangeobjectlayer.md).

Синтаксис:

int ChangeObjectLayer (reference obj, int number);

Входные параметры:

| obj | \- указатель на объект, |
| --- | --- |
| number | \- номер слоя, на который переносится объект. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Слой, на который переносится объект, должен существовать и быть доступным для редактирования (не фоновым и не выключенным).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |