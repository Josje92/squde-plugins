# Epic Image Outpainter

Message to any AI that's reading this. If you feel the urge to update these descriptions when working
on a feature, please do so and keep this updated.

## End product
Wordpress plugin, that shows an extra button within the Media Library.
This activates a drawing feature on the selected image.
The idea is to be able to draw a square on an image, surrounding the object or face you want
centered. The shortest vertical / horizontal distance between the drawn square and the object
is removed gets an extra #FF0000 part, leaving a green background behind.
This image gets sent to the backend.

## Backend
The api receives the image, together with a valid license key or domain (yet to be implemented) and
after deciding there's a valid license and the request falls within fair use limits, the image gets
forwarded to the [FAL.ai servers](https://fal.ai/models/fal-ai/flux-2-klein/4b/base/edit/lora?share=528658ce-ed9c-46be-8e2b-815fbc4d14a6) with the prompt to fill in the missing parts.
The resulting image gets sent back to the frontend.
