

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksDrawSlideFromFile - Отрисовать слайд в окне из текстового файла, содержащего блок RCDATA | Scroll [ [ [ ](ksdrawslidefromfilew.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](ksdrawslideex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksdrawslidefromfile_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksDrawSlideFromFile](kompasobject_ksdrawslidefromfile.md).

Синтаксис:

int ksDrawSlideFromFile ( void *Hwindow, char * fileName );

Входной параметр:

| Hwindow | \- дескриптор окна, |
| --- | --- |
| fileName | \- полное имя файла. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция предназначена для отладки слайдов. Позволяет просмотреть отредактированный слайд в окне диалога без перетрансляции тестовой библиотеки.

2\. При использовании Unicode следует использовать функцию [ksDrawSlideFromFileW](ksdrawslidefromfilew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |