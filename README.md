# hackathon-
fusion hackathon 
import streamlit as st
import tensorflow as tf
import numpy as np
from PIL import Image

# Agro Shield - Smart Crop Protection
st.set_page_config(page_title="Agro Shield", page_icon="🌱")
st.title("🌱 Agro Shield - Crop Protection AI")
st.write("Leaf photo upload pannunga, disease-a detect panni solution sollum")

# Load model (PlantVillage trained model)
@st.cache_resource
def load_model():
    model = tf.keras.models.load_model("agro_shield_model.h5")
    return model

# Disease database
DISEASE_INFO = {
    "Healthy": {"treatment": "Pay)