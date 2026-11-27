InstruHub
=========

.. list-table::
   :width: 100%
   :widths: 35 65
   :header-rows: 1

   * - Badge
     - Status
   * - Python versions
     - |mps-python|
   * - PyPI
     - |mps-pypi| |mps-downloads|

A package for managing multiple lab instruments for data acquisition, galvo control, and data processing.

Discover National Instruments devices attached to the acquisition computer through
NI-DAQmx. Use the reported device name when configuring a measurement. Device
discovery requires the NI driver on the host.

Installation
------------

Requires Python ``>=3.11``.

.. code-block:: console

   $ python -m pip install InstruHub

For an editable source installation:

.. code-block:: console

   $ git clone https://github.com/MartinPdeS/InstruHub.git
   $ cd InstruHub
   $ python -m pip install -e .

List connected NI devices
-------------------------

.. code-block:: python

   from InstruHub.utils.device_manager import device_manager

   device_manager.print_devices()

Contact
-------

For questions, contact `Martin Poinsinet de Sivry-Houle <mailto:martin.poinsinet.de.sivry@gmail.com?subject=InstruHub>`__.

License
-------

See the `InstruHub license <https://github.com/MartinPdeS/InstruHub/blob/HEAD/LICENSE>`__ for terms of use.

.. |mps-python| image:: https://img.shields.io/pypi/pyversions/instruhub.svg
   :alt: Supported Python versions
   :target: https://pypi.org/project/instruhub/

.. |mps-pypi| image:: https://img.shields.io/pypi/v/instruhub.svg
   :alt: PyPI version
   :target: https://pypi.org/project/instruhub/

.. |mps-downloads| image:: https://img.shields.io/pypi/dm/instruhub.svg
   :alt: Monthly PyPI downloads
   :target: https://pypistats.org/packages/instruhub
