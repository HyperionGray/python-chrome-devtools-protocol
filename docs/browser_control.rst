Browser Control
===============

The ``cdp.browser_control`` module provides a high-level browser automation
API built on top of the raw CDP domain modules and
:class:`~cdp.connection.CDPConnection`.  It offers a set of coroutines
similar to what Playwright or Puppeteer expose, without requiring an external
automation framework.

.. note::

   The I/O modules are available in the development version. PyPI 0.4.0
   contains the protocol bindings and lacks the ``io`` extra. To try these
   examples now, install from a checkout of this repository::

       python -m pip install 'inflection>=0.5,<0.6'
       python generator/generate.py
       python -m pip install '.[io]'

.. contents::
   :local:
   :depth: 2


Quick Start
-----------

Use the WebSocket URL for a disposable tab. Local Chrome's
``/json/list`` discovery endpoint returns a ``webSocketDebuggerUrl`` for
each page target.

.. code-block:: python

   import asyncio
   from cdp.connection import CDPConnection
   from cdp import browser_control as bc
   from cdp import page

   async def main():
       async with CDPConnection("ws://localhost:9222/devtools/page/ID") as conn:
           # Enable page events (required for wait_for_load)
           await conn.execute(page.enable())

           # Navigate and wait for the page to load
           await bc.navigate(conn, "https://example.com")
           await bc.wait_for_load(conn)

           # Read the heading text
           text = await bc.get_text(conn, "h1")
           print(f"Heading: {text}")

           # Click a link
           await bc.click(conn, "a")

           # Fill a form
           await bc.clear_and_type(conn, "input[name='q']", "hello world")
           await bc.press_key(conn, "Enter")

           # Capture a screenshot
           png_bytes = await bc.screenshot(conn)
           with open("page.png", "wb") as f:
               f.write(png_bytes)

   asyncio.run(main())


Check a browser-level connection
--------------------------------

A hosted browser service can provide a complete browser-level ``wss://`` URL.
Use browser-scoped commands such as ``Browser.getVersion`` on that connection.
The tab helpers above need a page-target connection or a client that routes
commands through an attached target session.

Set ``CDP_BROWSER_URL`` through your environment or secret store. For local
Chrome, use the browser-level ``webSocketDebuggerUrl`` from ``/json/version``.
If you are testing a `hosted virtual browser
<https://cloudbrowser.tv/virtual-browser>`_, use the full WebSocket URL issued
by the browser host. Keep the endpoint, including any authentication data,
out of source control and logs. Leave WebSocket wire debugging disabled when
using credential-bearing URLs.

.. code-block:: python

   import asyncio
   import os

   from cdp import browser
   from cdp.connection import CDPConnection, CDPError

   async def main():
       try:
           async with CDPConnection(os.environ["CDP_BROWSER_URL"], timeout=10) as conn:
               _, product, _, _, _ = await conn.execute(browser.get_version())
       except (CDPError, KeyError, asyncio.TimeoutError):
           raise SystemExit("Could not check the browser endpoint.") from None
       print(product)

   asyncio.run(main())

Exiting the connection context disconnects this client and leaves the
running browser and its tabs open.


Navigation
----------

.. autofunction:: cdp.browser_control.navigate
.. autofunction:: cdp.browser_control.reload
.. autofunction:: cdp.browser_control.go_back
.. autofunction:: cdp.browser_control.go_forward
.. autofunction:: cdp.browser_control.wait_for_load


Element Selection
-----------------

.. autofunction:: cdp.browser_control.query_selector
.. autofunction:: cdp.browser_control.query_selector_all


Element Interaction
-------------------

.. autofunction:: cdp.browser_control.click
.. autofunction:: cdp.browser_control.double_click
.. autofunction:: cdp.browser_control.hover
.. autofunction:: cdp.browser_control.type_text
.. autofunction:: cdp.browser_control.clear_and_type
.. autofunction:: cdp.browser_control.press_key
.. autofunction:: cdp.browser_control.focus
.. autofunction:: cdp.browser_control.select_option


Element Inspection
------------------

.. autofunction:: cdp.browser_control.get_text
.. autofunction:: cdp.browser_control.get_attribute
.. autofunction:: cdp.browser_control.get_bounding_box
.. autofunction:: cdp.browser_control.is_visible


Screenshots
-----------

.. autofunction:: cdp.browser_control.screenshot
.. autofunction:: cdp.browser_control.screenshot_element


JavaScript
----------

.. autofunction:: cdp.browser_control.evaluate
.. autofunction:: cdp.browser_control.evaluate_on_node


Waiting
-------

.. autofunction:: cdp.browser_control.wait_for_selector
.. autofunction:: cdp.browser_control.wait_for_event


Patterns and Recipes
--------------------

Waiting for an element before interacting
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   node = await bc.wait_for_selector(conn, "#submit-button", timeout=10)
   await bc.click(conn, node)


Checking visibility before clicking
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   if await bc.is_visible(conn, ".cookie-banner"):
       await bc.click(conn, ".cookie-banner .dismiss")


Reading all list items
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   items = await bc.query_selector_all(conn, "ul.results li")
   for node in items:
       text = await bc.get_text(conn, node)
       print(text)


Extracting a link href
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   href = await bc.get_attribute(conn, "a.download", "href")


Selecting a dropdown value
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   await bc.select_option(conn, "select#country", "US")


Keyboard shortcuts
~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   # Ctrl+A then Delete
   await bc.press_key(conn, "a", modifiers=2)   # Ctrl=2
   await bc.press_key(conn, "Delete")


Capturing a single element screenshot
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   png = await bc.screenshot_element(conn, "#logo")
   with open("logo.png", "wb") as f:
       f.write(png)


Running arbitrary JavaScript
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   count = await bc.evaluate(conn, "document.querySelectorAll('li').length")
   print(f"Found {count} list items")

   # Operate on a specific element
   checked = await bc.evaluate_on_node(
       conn, "input[type='checkbox']",
       "function() { return this.checked; }"
   )
