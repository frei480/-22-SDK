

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


| » Нет разделов более высокого уровня « EnableTaskAccess, PumpWaitingMessages - пример использования | Scroll |
| --- | --- |
  
void EnableTaskAccess_Example (void)

{

EnableTaskAccess(0); //запретили доступ к задаче

for(int i=0; i<10000; i)

{

LineSeg(10, 10i, 20, 10i, 1);

if(!(i%100))

{

//посылаем необрабатываемое сообщение своему приложению

//для выполнения процесса в фоновом режиме

::PostAppMessage(::GetCurrentTask(), 0, 0, 0);

// через каждые 100 отрезков обрабатываем очередь сообщений

// при этом Windows получает возможность выполнить свои

// действия (например переключиться на другую задачу)

PumpWaitingMessages();

}

}

EnableTaskAccess(1); //разрешили доступ к задаче

}; /* EnableTaskAccess_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |