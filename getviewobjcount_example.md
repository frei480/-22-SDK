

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


| » Нет разделов более высокого уровня « GetViewObjCount - пример использования | Scroll |
| --- | --- |
  
void GetViewObjCount_Example (void)

{

long n;

char buf[80];

LineSeg(20, 10, 20, 30, 1);

LineSeg(20, 30, 40, 30, 1);

LineSeg(40, 30, 40, 10, 1);

LineSeg(40, 10, 20, 10, 1);

n = GetViewObjCount(0); // в текущем виде/фрагменте

sprintf (buf,"Количество объектов=%5d);

Message(buf);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |