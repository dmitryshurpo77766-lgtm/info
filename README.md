Traceback (most recent call last):
  File "C:\Users\Student\AppData\Roaming\Python\Python313\site-packages\aiogram\client\session\base.py", line 87, in check_response
    json_data = self.json_loads(content)
  File "C:\Program Files\Python313\Lib\json\__init__.py", line 346, in loads
    return _default_decoder.decode(s)
           ~~~~~~~~~~~~~~~~~~~~~~~^^^
  File "C:\Program Files\Python313\Lib\json\decoder.py", line 345, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
               ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Program Files\Python313\Lib\json\decoder.py", line 363, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "C:\Users\Student\Desktop\пар\1.py", line 54, in <module>
    asyncio.run(main())
    ~~~~~~~~~~~^^^^^^^^
  File "C:\Program Files\Python313\Lib\asyncio\runners.py", line 195, in run
    return runner.run(main)
           ~~~~~~~~~~^^^^^^
  File "C:\Program Files\Python313\Lib\asyncio\runners.py", line 118, in run
    return self._loop.run_until_complete(task)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^
  File "C:\Program Files\Python313\Lib\asyncio\base_events.py", line 725, in run_until_complete
    return future.result()
           ~~~~~~~~~~~~~^^
  File "C:\Users\Student\Desktop\пар\1.py", line 47, in main
    await bot.delete_webhook(drop_pending_updates=True)
  File "C:\Users\Student\AppData\Roaming\Python\Python313\site-packages\aiogram\client\bot.py", line 1266, in delete_webhook
    return await self(call, request_timeout=request_timeout)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Student\AppData\Roaming\Python\Python313\site-packages\aiogram\client\bot.py", line 504, in __call__
    return await self.session(self, method, timeout=request_timeout)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Student\AppData\Roaming\Python\Python313\site-packages\aiogram\client\session\base.py", line 259, in __call__
    return cast(TelegramType, await middleware(bot, method))
                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Student\AppData\Roaming\Python\Python313\site-packages\aiogram\client\session\aiohttp.py", line 177, in make_request
    response = self.check_response(
        bot=bot,
    ...<2 lines>...
        content=raw_result,
    )
  File "C:\Users\Student\AppData\Roaming\Python\Python313\site-packages\aiogram\client\session\base.py", line 93, in check_response
    raise ClientDecodeError(msg, e, content) from e
aiogram.exceptions.ClientDecodeError: Failed to decode object
Caused from error: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
Content: Hello World!
ERROR:asyncio:Unclosed client session
client_session: <aiohttp.client.ClientSession object at 0x0000027D7FD30590>
ERROR:asyncio:Unclosed connector
connections: ['deque([(<aiohttp.client_proto.ResponseHandler object at 0x0000027D7FD35070>, 358513.0933756)])']
connector: <aiohttp.connector.TCPConnector object at 0x0000027D7FD301A0>

Process finished with exit code 1
