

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksEnableUndo - Включить/отключить отмену предыдущих операций | Scroll [ [ [ ](ksexecutekompascommand.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](isenabletaskaccess.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation - [ksDocument2D::ksEnableUndo](ksdocument2d_ksenableundo.md).

Синтаксис:

void ksEnableUndo (unsigned char enable);

Входные параметры:

| enable | \- признак отмены операций: 0 - отключить, 1 - включить. |
| --- | --- |
  
Примечания:

1\. Если enable=0, количество шагов отмены операций устанавливается равным нулю.

2\. Если enable=1, восстанавливается старое значение количества шагов отмены операций, измененное вызовом этого метода с параметром enable=0.

3\. Если метод ранее не вызывался, количество шагов отмены операций будет равно умолчательному значению.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |