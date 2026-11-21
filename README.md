# CIEtoFilm
### Spectral based negative film emulation DCTL using CIE color science

- CIE XYZ D50 linear input.
- Positive linear density output.
- PowerGrade included with halation, grain and MTF emulation.

### Film profiles
- Kodak Vision3 500T
- Kodak Vision3 250D
- Kodak EXR 200T
- Kodak EXR 100T

The approach used by this emulation was to create a virtual camera using the film spectral sensitivity function and "photograph" virtual targets with known XYZ color values,
the resulting output from the virtual camera is then compared with the target XYZ values and a matrix is calculated to transform the VC linear RGB values to a colorimetrically accurate CIE XYZ output,
this was accomplished by using dcamprof profile generation functionality and spectral database. The matrix is then reversed, allowing any CIE XYZ input to be transformed back to the positive linear film densities of our virtual camera.

Due to film having couplers that are not characterized in the SSF a subtractive matrix is required to get the emulation to have sufficient saturation, this is the RGB couplers control, default values are set by comparison to real film scans and can be used to match film in specific scenarios.

An additional pre-matrix knee control is useful to avoid highlights color shifts by soft limiting high values before going into the matrix transform.

### Limitations
CIEtoFilm uses a matrix based transform so more intricate color shifts may be not accurately represented, as an advantage the matrix approach produces less color artifacts while still providing a color space similar to scanned negative film.

---
<img width="2048" height="871" alt="CIEtoFilm_still" src="https://github.com/user-attachments/assets/b3301520-f395-4725-be82-3997cf2b51d5" />
<img width="2048" height="871" alt="Film_still" src="https://github.com/user-attachments/assets/83061c4e-592c-4766-bc95-68fcb3d6ec85" />
<img width="2048" height="871" alt="Rec709_still" src="https://github.com/user-attachments/assets/6db4d1d2-3146-434c-964b-91a81f0a247f" />
