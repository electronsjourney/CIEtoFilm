# CIEtoFilm
### Spectral based negative film emulation DCTL using CIE color science

The approach used by this emulation was to create a virtual camera using the film spectral sensitivity function and "photograph" virtual targets with known XYZ color values,
the resulting output from the virtual camera is then compared with the target XYZ values and a matrix is calculated to transform the VC linear RGB values to a colorimetrically accurate CIE XYZ output,
this was accomplished by using dcamprof profile generation functionality and spectral database. The matrix is then reversed, allowing any CIE XYZ input to be transformed back to the positive linear film densities of our virtual camera.

Due to film having couplers that are not characterized in the SSF a subtractive matrix is required to get the emulation to have sufficient saturation, this is the RGB couplers control, default values are set by comparison to real film scans and can be used to match film in specific scenarios.

An additional pre-matrix knee control is useful to avoid highlights color shifts by soft limiting high values before going into the matrix transform.

- PowerGrade included with halation, grain and MTF emulation.

### Film profiles
- Kodak Vision3 500T
- Kodak Vision3 250D
- Kodak EXR 200T
- Kodak EXR 100T

### Usage
The DCTL expects a CIE XYZ D50 linear input and outputs a positive linear image that can be then transformed in any gamma as needed, for example linear to cineon log to go into a print film lut or film out.

### Limitations
CIEtoFilm uses a matrix based transform so more intricate color shifts may be not accurately represented, as an advantage the matrix approach produces less color artifacts while still providing a color space similar to scanned negative film.

---
<img width="2048" height="871" alt="Alexa_CTF" src="https://github.com/user-attachments/assets/dd5cd198-f7ca-4efc-8526-36426ebb3f14" />
<img width="2048" height="871" alt="Kodak_Film" src="https://github.com/user-attachments/assets/c31cf4ff-ad8c-4167-a641-9e19e0fb965e" />
<img width="2048" height="871" alt="Alexa_709" src="https://github.com/user-attachments/assets/04a11838-6376-4064-8526-988953608d09" />

