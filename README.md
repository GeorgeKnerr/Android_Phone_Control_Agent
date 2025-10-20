# Android Phone Control Agent with Qwen 3 VL - Complete Implementation Guide

![alt text](firefox_wuZjocmz0X.png)

## Overview
android_phone_control_agent is a Python-based mobile automation agent that uses Qwen3-VL vision-language models to visually understand and interact with Android devices through ADB commands. This guide combines official documentation with practical implementation insights from testing.

## Features

### 🤖 AI-Powered Automation
- **Vision-Language Understanding**: Leverages Qwen3-VL models (4B, 8B, or 30B MoE) for visual screen analysis
- **Natural Language Tasks**: Describe tasks in plain English - no scripting required
- **Context-Aware Actions**: Maintains action history and learns from previous interactions
- **Intelligent Decision Making**: Uses reasoning and observation to determine optimal actions

### 🎮 Advanced Control Capabilities
- **Multi-Action Support**: 
  - **Tap**: Precise coordinate-based clicking with normalized positioning
  - **Swipe**: Directional scrolling (up/down/left/right) for navigation
  - **Type**: Text input with automatic field detection and special character handling
  - **Wait**: Smart delays for app loading and UI transitions
  - **Terminate**: Graceful task completion with success/failure status
- **Adaptive Coordinates**: Automatic conversion between normalized (0-1) and pixel coordinates
- **Screen Resolution Detection**: Auto-detect device resolution via ADB

### 🛡️ Reliability & Error Handling
- **Intelligent Loop Detection**: 
  - Tracks repeated actions at same screen locations
  - Detects when agent taps the same coordinates multiple times
  - Identifies when screen hasn't changed despite actions
  - Configurable threshold (default: 3 repetitions)
- **Anti-Repetition Warnings**: 
  - **CRITICAL ALERTS**: Agent receives prominent warnings when stuck in loops
  - **Contextual Guidance**: Provides specific alternatives (try swiping, go to home, use search)
  - **Failure Context**: Shares history of what didn't work to prevent retry of failed approaches
  - **Forced Strategy Changes**: Mandates completely different actions when repetition detected
- **Screen Change Monitoring**: MD5 hash comparison detects when UI hasn't updated
- **Retry Logic**: Configurable max retries for failed actions (default: 3 consecutive failures)
- **Failure Tracking**: 
  - Comprehensive logging of failed attempts with screenshots
  - Recent failures shared with model to inform future decisions
  - Coordinates and element names tracked for pattern analysis
- **Task Verification**: Final completion check after max cycles reached using vision model

### 🖥️ User Interfaces

#### Web UI (Gradio-based)
- **Live Device Preview**: Real-time screenshot display during task execution
- **Interactive Controls**: 
  - Launch/stop tasks with visual feedback
  - Adjust max cycles on-the-fly
  - Manual refresh and log clearing
- **Configuration Management**:
  - Auto-detect resolution button
  - Visual settings editor with validation
  - Real-time JSON configuration editing
- **Execution Monitoring**:
  - Live log streaming with color-coded messages
  - Task status indicators
  - Screenshot history tracking

#### Command Line Interface
- **Simple Execution**: `python phone_agent.py "your task"`
- **Session Logging**: Automatic UTF-8 encoded log files per session
- **Progress Tracking**: Detailed cycle-by-cycle output

### ⚙️ Configuration Options
- **Device Settings**: Device ID, screen width/height, screenshot directory
- **Task Execution**: Max retries, max cycles, loop detection threshold, step delays
- **AI Model Parameters**: Temperature (creativity), max tokens, model selection
- **Performance Tuning**: Flash Attention 2 support, visual debugging mode
- **Platform Compatibility**: Cross-platform support (Windows/Linux) with UTF-8 encoding

### 📊 Monitoring & Debugging
- **Rich Logging**: Multi-handler logging (console + file) with UTF-8 support
- **Screenshot History**: Automatic capture and storage of all screen states
- **Action History**: Detailed tracking with coordinates, timestamps, and element names
- **Visual Debug Mode**: Optional annotated screenshots for troubleshooting
- **Repetition Warnings**: Alerts when agent enters failure loops

### 🔧 Developer Features
- **Modular Architecture**: Separate concerns (UI, agent logic, VL model)
- **Extensible Actions**: Easy to add new action types
- **Context Management**: Rich context dictionary for state tracking
- **Platform Detection**: Automatic Windows/Linux adaptation
- **Model Flexibility**: Support for both dense and MoE model variants

### 🚀 Performance Optimizations
- **Image Resizing**: Automatic downscaling of large screenshots to prevent OOM
- **CUDA Memory Management**: Automatic cache clearing around inference
- **Batch Processing**: Efficient processor utilization
- **Flash Attention**: Optional Flash Attention 2 for faster inference

## Reference
- [Qwen3-VL GitHub](https://github.com/QwenLM/Qwen3-VL)
- [Qwen3-VL GitHub Agentic Notebooks - Wise to spend time here.](https://github.com/QwenLM/Qwen3-VL/tree/main/cookbooks)
- [Qwen3-VL-8B-Instruct-FP8 Model on HuggingFace](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct-FP8)
- [Android Studio, will include adb](https://developer.android.com/studio?utm_source=android-studio)
- [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
- [Inspiration and base code for this repo - OminousIndustries](https://github.com/OminousIndustries/PhoneDriver)

## System Architecture
- **Vision-powered automation**: Uses Qwen3-VL to visually understand phone screens
- **ADB integration**: Controls Android devices via ADB commands
- **Natural language tasks**: Describe tasks in plain English
- **Web UI**: Built-in Gradio interface for easy control
- **Real-time feedback**: Live screenshots and execution logs

## Prerequisites

### Hardware Requirements
- **GPU**: 
  - Minimum: 24GB VRAM for 8B dense model (tested on RTX 3090 Mobile)
  - High-end: 128GB for 30B MoE model (tested on Strix Halo)
- **Python**: Version 3.10+
- **Android device**: Android 5.0+ with USB debugging capability
- **USB cable**: USB-C recommended for stability

### Software Requirements
- Git for repository cloning
- ADB (Android Debug Bridge)
- CUDA-compatible GPU drivers
- Text editor (Visual Studio Code recommended)

## Step 1: Enable Developer Mode on Android Phone

*Note: This crucial step was omitted in the original demonstration but is essential*

1. Open **Settings** on your Android device
2. Navigate to **About Phone**
3. Find **Build Number** (may be under Software Information)
4. Tap **Build Number** seven times rapidly
5. You'll see: "You are now a developer!"
6. Return to main Settings menu
7. Enter **Developer Options** (usually under System)
8. Enable:
   - **USB Debugging** ✓
   - **Stay Awake** (recommended) ✓
   - **Disable permission monitoring** (optional)

## Step 2: Install Android Debug Bridge (ADB)

### Windows 10:

1. Install Android Studio & Update SDK tools
    - https://developer.android.com/studio?utm_source=android-studio
2. Or, Download ADB Platform Tools:
    - https://developer.android.com/studio/releases/platform-tools
    - Extract to C:\devtools\adb and add to PATH


### Linux/Ubuntu:
```bash
sudo apt update
sudo apt install adb
```

### macOS:
```bash
brew install android-platform-tools
```

## Step 3: Clone Repository and Set Up Environment

```bash
# Clone the official repository
git clone https://github.com/GeorgeKnerr/android_phone_control_agent.git
cd android_phone_control_agent

# Create virtual environment (important!)

# Using Conda
conda create -n android_phone_control_agent
conda activate android_phone_control_agent


## OR Using Venv

python -m venv android_phone_control_agent

# Activate virtual environment
# Windows:
android_phone_control_agent\Scripts\activate
# Linux/Mac:
source android_phone_control_agent/bin/activate
```

## Step 4: Install Dependencies

### Install Transformers from Source
*Critical for Qwen3-VL compatibility*

```bash
# Install from source (required for latest Qwen3-VL support)
python -m pip install git+https://github.com/huggingface/transformers

# Note: v4.57.0 will be the stable version when released
# pip install transformers==4.57.0

# Install other requirements (Windows can't use flash-attn, as it does not install succefully, android_phone_control_agent still works on Windows)
python -m  pip install huggingface_hub pillow gradio qwen_vl_utils requests accelerate hf_xet


# Install other requirements (Linux with flash-attn)
python -m  pip install huggingface_hub pillow gradio qwen_vl_utils requests accelerate hf_xet flash-attn
```

## Step 5: Connect and Verify Android Device

1. Connect Android phone via USB
2. On phone popup, select **"Allow USB Debugging"**
3. Check "Always allow from this computer"
4. Verify connection:

```bash
adb devices
```

Expected output:
```
List of devices attached
[device-id]    device
```

If showing "unauthorized", check phone for permission dialog.

## Step 6: Model Configuration

### Choosing the Right Model

Based on extensive testing, here are the recommendations:

#### Option 1: **8B Dense Model (Recommended)** ✓
*Best performance/speed balance as demonstrated in testing*<br>
[Qwen3-VL-8B-Instruct-FP8](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct-FP8) - HuggingFace Link - About 11Gb of VRAM Required.

Edit `qwen_vl_agent.py`:
```python
model_name: str = "Qwen/Qwen3-VL-8B-Instruct"
```

#### Option 2: 4B Dense Model (Lightweight)
*For systems with limited VRAM*
```python
model_name: str = "Qwen/Qwen3-VL-4B-Instruct"
```

#### Option 3: 30B MoE Model (High-end)
*Not recommended - testing showed 8B dense performed better*

For MoE models, additional changes required:

```python
# In qwen_vl_agent.py

# Comment out the dense model import:
#from transformers import Qwen3VLForConditionalGeneration, AutoProcessor

# Uncomment MoE import:
from transformers import Qwen3VLMoeForConditionalGeneration, AutoProcessor

# Also change line 61:
self.model = Qwen3VLMoeForConditionalGeneration.from_pretrained(
```

### Performance Insights from Testing
- 8B dense model outperformed 30B MoE variant
- Significantly faster inference (~3-5x speed improvement)
- More stable on consumer hardware
- Suitable for 24GB VRAM GPUs


### Download Model from HuggingFace
DOS
```dos
# Validate you setup your env var:
echo %HF_TOKEN%

# Set HuggingFace Access Token Persistently
setx HF_TOKEN "%HF_TOKEN%"

# Set HuggingFace Access Token Session Only
set HF_TOKEN "%HF_TOKEN%"

# Set Model directory Persistently
setx HF_HOME "C:\<parent_dir>\models\huggingface"

# Set Model directory Session Only
set HF_HOME "C:\<parent_dir>\models\huggingface"

# Get Model
hf download Qwen/Qwen3-VL-8B-Instruct-FP8 --local-dir "C:\models\Qwen3-VL-8B-Instruct-FP8"

```


## Step 7: Configure Device Settings

### Get Device Resolution
```bash
adb shell wm size
Physical size: 1440x2960
```

### Configure in `config.json`:
```json
{
   "device_id": null,
   "screen_width": 1440,
   "screen_height": 2960,
   "screenshot_dir": "./screenshots",
   "max_retries": 3,
   "use_flash_attention": true,
   "temperature": 0.1,
   "max_tokens": 512,
   "step_delay": 1.5,
   "enable_visual_debug": true
}
```

### Configuration Parameters Explained:
- **device_id**: Specific Android device ID (null = auto-detect first device)
- **screen_width**: Device screen width in pixels
- **screen_height**: Device screen height in pixels
- **screenshot_dir**: Directory path for storing captured screenshots
- **max_retries**: Maximum retry attempts for failed actions
- **use_flash_attention**: Enable Flash Attention 2 for faster inference
- **temperature**: Model creativity (0.0-1.0, lower = more deterministic)
- **max_tokens**: Maximum response length from the model
- **step_delay**: Wait time between actions in seconds
- **enable_visual_debug**: Enable visual debugging features and enhanced logging

## Step 8: Launch the Application

### Option A: Web UI (Recommended)
```bash
python ui.py
```
Navigate to: `http://localhost:7860`

Features:
- Visual interface with live preview
- Auto-detect resolution in Settings tab
- Real-time execution logs
- Screenshot history

### Option B: Command Line
```bash
python phone_agent.py "your task here"
```

Examples:
```bash
python phone_agent.py "Open Chrome and search for weather"
python phone_agent.py "Take a screenshot"
python phone_agent.py "Open WhatsApp and message John"
```

## Usage Examples

### Basic Navigation Tasks
- "Open Chrome"
- "Go to home screen"
- "Open Settings app"
- "Switch to recent apps"

### Complex Multi-Step Tasks
- "Open Facebook app and comment on a post"
- "Search for restaurants nearby in Google Maps"
- "Open WhatsApp and send 'Hello' to [contact]"
- "Take a photo and share it on Instagram"

### Testing Results from Live Demo
*Reference: Transcript 8:55-14:18*

1. **Chrome Navigation** (8:57): Quick and accurate
2. **Facebook Interaction** (10:32): Successfully posted but occasionally on wrong post
3. **WhatsApp Messaging** (12:53): Autonomous message composition worked

## Important Warnings and Safety Considerations

### ⚠️ Autonomous Behavior Risks
Based on live testing demonstrations:

1. **Context Misinterpretation** (11:55-12:11):
   - Agent may interact with wrong UI elements
   - Posted comment on unintended post
   - Always supervise critical tasks

2. **No Safety Guardrails** (14:00-14:18):
   - Model will execute potentially harmful requests
   - Successfully sent threatening messages in test
   - No built-in refusal mechanisms

3. **Recommendations**:
   - Always test on dummy/burner accounts first
   - Never use on primary social media or banking apps
   - Supervise all agent actions
   - Implement custom safety checks if needed

## Troubleshooting Guide

### Common Issues and Solutions

#### Device Not Detected
```bash
# Restart ADB server
adb kill-server && adb start-server

# Check USB debugging is enabled
# Try different USB ports/cables
# Reinstall device drivers (Windows)
```

#### Model Loading Errors
- Ensure correct model class for dense vs MoE
- Verify transformers installed from source
- Check CUDA compatibility
- Monitor VRAM usage with `nvidia-smi`

#### Incorrect Tap Locations
- Use auto-detect in Web UI Settings
- Manually verify resolution: `adb shell wm size`
- Adjust `screen_width` and `screen_height` in config.json
- Ensure phone screen stays on

#### Out of Memory Errors
Solutions in order of preference:
1. Use 8B model instead of 30B
2. Try 4B model for minimal VRAM
3. Reduce `max_tokens` in config
4. Enable `use_flash_attention`
5. Close other GPU applications

#### Slow Performance
- Switch from 30B MoE to 8B dense model
- Enable Flash Attention 2
- Reduce `step_delay` if actions are too slow
- Check GPU thermal throttling

### Windows-Specific

**Issue: Unicode errors in console**
- Solution: Use Windows Terminal or enable UTF-8 in legacy console
- Or: Run with UTF-8 mode: `python -X utf8 ui.py`

## Development

+ If you plan to develop or run tests, add this short section:
+
+ ### Running Tests
+
+ ```bash
+ # Run unit / integration tests
+ pytest tests/
+ ```
+
+ ### Code Style
+
+ ```bash
+ # Format code
+ black .
+
+ # Lint
+ flake8 .
+ ```

## How It Works

### Execution Pipeline
1. **Screenshot Capture**: ADB captures current screen
2. **Visual Analysis**: Qwen3-VL analyzes UI elements
3. **Action Planning**: Determines optimal action (tap/swipe/type)
4. **Command Execution**: Sends ADB commands to device
5. **Verification**: Checks action success
6. **Iteration**: Continues until task completion or max cycles

### Supported Actions
- **Tap**: Click on specific coordinates
- **Swipe**: Scroll or navigate between screens
- **Type**: Input text into fields
- **Back**: Navigate back
- **Home**: Return to home screen
- **Recent Apps**: Open app switcher

## Project Structure
```
android_phone_control_agent/
├── qwen_vl_agent.py      # Main model configuration
├── phone_agent.py        # Command line interface
├── ui.py                 # Gradio web interface
├── config.json           # Device and model settings
├── Images/               # Documentation images
└── utils/               # Helper utilities
```
## Conclusion

Based on extensive testing, the **Qwen3-VL-8B-Instruct** dense model provides the optimal balance of performance, speed, and hardware requirements for Android phone automation. While the system successfully demonstrates autonomous navigation and interaction capabilities, users must remain vigilant about potential misinterpretation risks and always supervise agent actions, especially when dealing with sensitive applications or communications.