Avnet has a [wireless PMOD board](https://www.avnet.com/shop/us/products/avnet-engineering-services/aes-pmod-mur-1dx-g-3074457345635248169/) designed to plug into the Zedboard. There is out of the box PetaLinux driver support for it, but the associated firmware requires adding a separate recipe to the Zedboard PetaLinux project to get them included as part of the rootfs image, because the Zedboard BSP does not include that recipe out of the box.

The recipe file itself can be extracted from the [Minized BSP](http://avnet.me/zedsupport), the Minized using the same chip for its onboard wireless. To get the recipe file, perform the following steps.

1. Create a PetaLinux project using the Minized BSP.
    `petalinux-create --type project --source <BSP_PATH>/minized_sbc_base_2020_2.bsp --name <PROJECT_NAME>`
2. The Murata firmware recipe is located inside of:
    `<PROJECT>/project-spec/meta-avnet/recipes-utils/minized-wireless`
3. The simplest way of copying it over would be to copy the minized-wireless directory over into the Zedboard project.
    * Put the minized-wireless directory into `project-spec/meta-user/recipes-apps` directory of the Zedboard project.
    * Edit the `project-spec/meta-user/conf/user-rootfsconfig` and add `CONFIG_minized-wireless` to the end.
4. Build the project.
