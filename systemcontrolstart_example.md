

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


| » Нет разделов более высокого уровня « SystemControlStart - Пример использования | Scroll |
| --- | --- |
  
void SystemControlStart_Example (void)

{

//построить заштрихованный квадрат

LineSeg (20, 30, 70, 30, 1);

LineSeg (70, 30, 70, 80, 1);

LineSeg (70, 80, 20, 80, 1);

LineSeg (20, 80, 20, 30, 1);

//штриховка появится только после возвращения управления библиотеке

SystemControlStart (0);

reference p = Hatch(0, 45, 2, 0, 0, 0);

LineSeg (20, 30, 70, 30, 1);

LineSeg (70, 30, 70, 80, 1);

LineSeg (70, 80, 20, 80, 1);

LineSeg (20, 80, 20, 30, 1);

EndObj();

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |