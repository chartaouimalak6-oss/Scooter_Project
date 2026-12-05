# \# Scooter Project – Sensor-Based BLDC Motor Controller

# 

# \## 1. Project Overview

# 

# This project aims to develop a sensor-based Brushless DC (BLDC) motor controller for an electric scooter.

# 

# The controller uses three Hall-effect sensors to detect the rotor position and control the motor using a six-step commutation technique.

# 

# It also includes PWM generation, potentiometer-based speed control, and brake management.

# 

# \*\*Target Board:\*\* Infineon AURIX TC375 Lite Kit V2

# 

# \*\*Programming Language:\*\* C

# 

# \*\*Development Environment:\*\* AURIX Development Studio (ADS)

# 

# \## 2. Repository Files

# 

# | File | Description |

# |---|---|

# | `Cpu0\_Main.c` | Main C source file implementing the BLDC motor control application. |

# | `ESC PCB 3PWM.pdsprj` | Proteus project file for the electronic circuit simulation. |

# | `ESC PCB 3PWM - CADCAM.ZIP` | Archive containing PCB design and manufacturing files. |

# | `.gitignore` | Defines files that Git must ignore, including Proteus workspace files. |

# | `README.md` | Documentation describing the project and its configuration. |

# 

# \## 3. Hardware Pin Mapping

# 

# The following pin assignments are taken from the `CONFIGURATION` section of `Cpu0\_Main.c`.

# 

# | Signal | AURIX Pin | Function |

# |---|---|---|

# | Hall A | P00.1 | Hall sensor A input |

# | Hall B | P00.2 | Hall sensor B input |

# | Hall C | P00.3 | Hall sensor C input |

# | Brake | P00.4 | Brake input |

# | AH | P02.0 | Phase A high-side PWM output |

# | BH | P02.1 | Phase B high-side PWM output |

# | CH | P02.3 | Phase C high-side PWM output |

# | AL | P02.4 | Phase A low-side output |

# | BL | P02.5 | Phase B low-side output |

# | CL | P02.6 | Phase C low-side output |

# | Potentiometer | AN36 | Analog speed-control input |

# 

# \## 4. Configuration Switches

# 

# The following values are currently configured in `Cpu0\_Main.c`.

# 

# | Switch | Current Value | Description |

# |---|---:|---|

# | `DIAG\_MODE` | 1 | Enables diagnostic mode, generating PWM on the AH output without normal Hall-based commutation. |

# | `DIAG\_USE\_POT` | 1 | Uses the potentiometer to control the PWM duty cycle in diagnostic mode. |

# | `BRAKE\_MODE` | 1 | Selects dynamic braking mode using the low-side outputs according to the braking logic. |

# 

# \*\*Important:\*\* With `DIAG\_MODE = 1`, the controller operates in diagnostic mode rather than normal Hall-sensor-based motor operation.

# 

# Setting `DIAG\_MODE = 0` selects the normal motor-control mode.

# 

# \## 5. Motor Control Principle

# 

# The controller is designed around six-step BLDC commutation.

# 

# The general operating principle is:

# 

# 1\. The three Hall sensors detect the rotor position.

# 2\. The controller reads the Hall sensor signals.

# 3\. The corresponding motor phases are selected.

# 4\. PWM signals control the high-side outputs.

# 5\. The potentiometer provides the speed reference.

# 6\. The brake input manages the braking operation.

# 

# In diagnostic mode, PWM generation can be tested independently of normal Hall-sensor commutation.

# 

# \## 6. Hardware and Software

# 

# \### Hardware

# \- Infineon AURIX TC375 Lite Kit V2

# \- BLDC motor

# \- Three Hall-effect sensors

# \- Potentiometer

# \- Brake input

# \- Three-phase motor driver and power stage

# 

# \### Software

# \- AURIX Development Studio

# \- C programming language

# \- Infineon iLLD libraries

# \- Proteus for circuit simulation

# 

# \## 7. Notes

# 

# \- Proteus `.workspace` files contain machine-specific settings and are not part of the shared project.

# \- All `.workspace` files are excluded from Git version control through `.gitignore`.

# \- Pin assignments and configuration values should be checked against the source code.

# \- Hardware connections should be verified before powering the motor.



