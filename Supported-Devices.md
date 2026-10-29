Supported Devices

This page lists hardware targeted by reMESA and devices that have been tested so far.

Intel Poulsbo (GMA 500 / PowerVR SGX535)

SGX535-reMESA targets Intel Poulsbo systems equipped with the PowerVR SGX535 GPU.

The following chipsets belong to the Poulsbo family:

Chipset| GPU| Status
Intel US15W| PowerVR SGX535| Targeted
Intel US15WP| PowerVR SGX535| Targeted
Intel US15WPT| PowerVR SGX535| Targeted
Intel US15L| PowerVR SGX535| Targeted
Intel US15X| PowerVR SGX535| Targeted

Known Poulsbo Devices

Here are some computers known to have shipped with Poulsbo graphics. This is not a complete list, and some models were also sold with different hardware configurations.

Device| Status
Dell Inspiron Mini 12 (1210)| Hardware tested
Sony VAIO P (original Poulsbo models)| Not tested
Sony VAIO X| Not tested
ASUS Eee PC 1101HA| Not tested
Acer Aspire One 751h| Not tested
Fujitsu LifeBook U2010 / U820| Not tested
Panasonic Toughbook CF-U1 (Poulsbo configurations)| Not tested

Hardware Testing

The Dell Inspiron Mini 12 is currently the primary testing device.

Hardware rendering has been demonstrated on its SGX535, including triangles, indexed geometry, depth operations, and GLXGears at 1280×800.

This does not mean the driver is ready for general use. Kernel integration, memory management, synchronization, and compatibility testing are still in progress.

Other PowerVR Platforms

Platform| GPU| Status
Intel Oak Trail / GMA 600| SGX535-family| Not yet validated
PowerVR SGX544 platforms| SGX544| Separate research project

Oak Trail is not part of the Poulsbo chipset family and should not be assumed compatible without testing.

Want to Help Test?

If you own a Poulsbo-based device, feel free to open an issue in the "SGX535-reMESA repository" (https://github.com/gabrieelgama/SGX535-reMESA).

Please include your device model, chipset, PCI graphics ID, kernel version, and any relevant test results.

I'll update this page as more hardware gets tested.