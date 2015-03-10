Welcome to the unity-survival-shooter-tutorial wiki!

In part 2, the move animation may not trigger immediately - when this happens, the move animation will start playing only after the idle animation has finished playing even if the player is moving. If this happens, make sure that the "has exit time" property on idle state is unchecked in the animation controller.