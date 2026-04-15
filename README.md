# redesigned-octo-parakeet
import streamlit as st from openai import OpenAI st.title("AI TTS") k = st.sidebar.text_input("Key", type="password") if k:  t = st.text_area("Text:")  v = st.selectbox("Voice:", ["alloy", "nova", "shimmer"])  if st.button("Convert") and t:   r = OpenAI(api_key=k).audio.speech.create(model="tts-1", voice=v, input=t)   st.audio(r.content)
